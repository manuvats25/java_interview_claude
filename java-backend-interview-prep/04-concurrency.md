# 04 — Multithreading & Concurrency

**Calibration first.** In my 16 dated reports, concurrency appeared in 2 (R9 Mastercard, R10 PayPal) and both times *shallow*: "what is a thread pool and how does it work", "how would you handle concurrent employee updates", plus follow-ups on scaling. Meanwhile every 2026 trend source says the same thing: **concurrency is where seniority shows, and juniors are filtered out here rather than expected to shine.**

So the honest strategy at 1–2 YOE is:

> Master a **narrow** set — thread creation, ExecutorService, `synchronized` vs `volatile` vs Atomic, race conditions, deadlock, ConcurrentHashMap — well enough to sound like you've actually written concurrent code. Then stop. Do **not** grind `AbstractQueuedSynchronizer`, `ForkJoinPool` internals, or memory-barrier semantics.

---

## Priority map

| Topic | Priority | Why |
|---|---|---|
| Thread vs Runnable vs Callable | 🔴 | Universal opener |
| ExecutorService & thread pools | 🔴 | `[REAL]` R9 asked verbatim |
| Race condition + `synchronized` | 🔴 | Always the follow-up |
| `volatile` vs `synchronized` vs `Atomic` | 🔴 | The classic three-way distinction; 2026 sources call it a differentiator |
| Deadlock — cause + prevention | 🔴 | Always asked once threads come up |
| ConcurrentHashMap | 🟠 | Covered in file 02; here just the concurrency angle |
| `CompletableFuture` | 🟠 | `[REAL]` on LinkedIn checklist (Future vs CompletableFuture) |
| Thread lifecycle / states | 🟠 | Cheap, sometimes asked |
| `wait`/`notify` producer-consumer | 🟠 | Classic; "print even-odd using threads" is its interview form |
| `ReentrantLock` vs `synchronized` | 🟠 | Good follow-up depth |
| Java Memory Model (happens-before) | 🟡 | Know the *phrase* and what it guarantees |
| `CountDownLatch`, `Semaphore`, `CyclicBarrier` | 🟡 | Name + one-line use case |
| `ThreadLocal` | 🟡 | Matters because of the Spring/thread-pool leak |
| ForkJoinPool internals, AQS, `StampedLock` | 🟢 | Skip |
| Reactive / WebFlux | 🟢 | Skip unless the JD names it |

---

## 1. Creating threads — 🔴

**What.** A thread is an independent path of execution scheduled by the OS. In Java, `java.lang.Thread` is a thin wrapper over an OS thread (a *platform* thread).

**Why.** To do work concurrently — overlap I/O waits, use multiple cores, keep a server responsive while requests are in flight.

**How.** Four ways, and being able to list them in order of preference *is* the answer:

```java
// 1. Extend Thread — worst. Burns your single inheritance slot.
class Worker extends Thread { public void run() { ... } }
new Worker().start();

// 2. Implement Runnable — the classic correct answer. Separates task from execution.
Runnable task = () -> process(order);
new Thread(task).start();

// 3. Callable + ExecutorService — returns a value and can throw a checked exception.
Callable<Invoice> job = () -> generateInvoice(order);
Future<Invoice> future = executor.submit(job);
Invoice inv = future.get();          // blocks

// 4. CompletableFuture — async composition without blocking.
CompletableFuture.supplyAsync(() -> generateInvoice(order), executor)
                 .thenApply(this::toDto);
```

**Internal logic.** `start()` asks the JVM to allocate a new OS thread and invoke `run()` on it. Calling `run()` **directly** just executes the method on the current thread — no concurrency at all. That's the most-asked trap in this whole area. A thread also cannot be restarted: calling `start()` twice throws `IllegalThreadStateException`.

**Real-world example.**
> "In practice I've almost never written `new Thread(...)` in a Spring service. Concurrency came from either the servlet container's request thread pool, an `@Async` method backed by a `ThreadPoolTaskExecutor`, or a `CompletableFuture` fanning out two independent downstream calls. Raw thread creation in a web app is usually a smell — you get unbounded thread growth with no back-pressure."

**Interview Answer.**
> "There are two low-level ways — extend `Thread` or implement `Runnable` — and I prefer `Runnable` because it separates the task from the execution mechanism and doesn't consume my single inheritance. `Callable` is the same idea but returns a result and can throw a checked exception, which is why it pairs with `ExecutorService`. In real backend code I don't create threads manually at all; I submit tasks to a managed pool."

**Common mistake.** Saying `run()` and `start()` are interchangeable. Also: claiming Runnable is "faster" — it isn't, it's a design choice.

**Follow-ups**
- `[INFERRED]` `Runnable` vs `Callable`? → `run()` returns void and can't throw checked exceptions; `call()` returns `V` and can throw. `Callable` is submitted to an executor and gives you a `Future`.
- `[INFERRED]` What are the thread states? → NEW → RUNNABLE → (BLOCKED | WAITING | TIMED_WAITING) → TERMINATED. Note that Java has no "RUNNING" state — RUNNABLE covers both ready and running, because the JVM can't see the OS scheduler's decision.
- `[INFERRED]` What is a daemon thread? → A background thread that does not prevent JVM exit. GC threads are daemons. Set with `setDaemon(true)` **before** `start()`.
- `[INFERRED]` `sleep()` vs `wait()`? → `sleep()` is a `Thread` static method, keeps any locks it holds, and wakes on time. `wait()` is an `Object` method, **releases the monitor**, and must be called inside a `synchronized` block; it wakes on `notify`/`notifyAll`/timeout.

---

## 2. ExecutorService & thread pools — 🔴 `[REAL]` R9: *"What is a Java Thread Pool? How does it work?"*

**What.** A pool of pre-created worker threads that pull tasks from a shared queue.

**Why.** Three reasons — say all three:
1. **Thread creation is expensive** (~1 MB stack each, plus an OS syscall). Reuse amortises it.
2. **Bounding.** Unbounded thread creation under load exhausts memory and thrashes the scheduler. A pool caps concurrency.
3. **Decoupling** task submission from execution policy — you can change the pool without touching the tasks.

**How.**
```java
ExecutorService pool = Executors.newFixedThreadPool(10);
Future<Report> f = pool.submit(() -> buildReport(id));
Report r = f.get(5, TimeUnit.SECONDS);     // always use the timeout overload

pool.shutdown();                            // no new tasks; finishes queued ones
if (!pool.awaitTermination(30, TimeUnit.SECONDS)) {
    pool.shutdownNow();                     // interrupts running tasks
}
```

**Internal logic — the part that wins the follow-up.** Everything from `Executors` is really a `ThreadPoolExecutor`. Its submission algorithm:

```
task arrives
 ├─ poolSize < corePoolSize          → create a new core thread (even if others are idle)
 ├─ else queue.offer(task) succeeds  → task waits in the queue
 ├─ else poolSize < maximumPoolSize  → create a new non-core thread
 └─ else                             → RejectedExecutionHandler
```

**The consequence people miss:** with an **unbounded** queue (`LinkedBlockingQueue`, which `newFixedThreadPool` uses), the queue never fails to accept, so `maximumPoolSize` is **never reached** — the pool never grows past core, and the queue grows until you hit `OutOfMemoryError`. That's the whole reason to prefer an explicit `ThreadPoolExecutor` with a bounded queue in production:

```java
new ThreadPoolExecutor(
    10, 50, 60L, TimeUnit.SECONDS,
    new ArrayBlockingQueue<>(1000),                       // BOUNDED — back-pressure
    new ThreadFactoryBuilder().setNameFormat("order-%d").build(),
    new ThreadPoolExecutor.CallerRunsPolicy());           // throttles the submitter
```

Rejection policies: `AbortPolicy` (default, throws), `CallerRunsPolicy` (submitter executes it — natural back-pressure), `DiscardPolicy`, `DiscardOldestPolicy`.

**Sizing rule of thumb:** CPU-bound ≈ number of cores. I/O-bound ≈ cores × (1 + wait/service ratio) — in practice much larger, e.g. 50–200 for a service that mostly waits on HTTP/DB. Never quote a formula without saying "and then I'd measure."

**Real-world example.**
> "We had a nightly job enriching ~200k records by calling a third-party API. Sequentially it took hours. I moved it to a fixed pool of 20 with a bounded queue and `CallerRunsPolicy`, which capped concurrency so we stayed inside the vendor's rate limit and got natural back-pressure instead of an OOM. Runtime dropped to about 15 minutes."

**Interview Answer.**
> "A thread pool keeps a set of reusable worker threads fed by a task queue, so you pay thread-creation cost once and cap how much concurrency you allow. Internally `ThreadPoolExecutor` first grows to core size, then queues, then grows to max size, then rejects. The subtlety is that `Executors.newFixedThreadPool` uses an unbounded queue, so it never grows past core and can OOM under load — in production I configure a `ThreadPoolExecutor` directly with a bounded queue and a rejection policy."

**Common mistake.** Not calling `shutdown()` — non-daemon pool threads keep the JVM alive. And calling `future.get()` with no timeout, which can hang a request thread forever.

**Follow-ups**
- `[INFERRED]` Types from `Executors`? → `newFixedThreadPool`, `newCachedThreadPool` (unbounded threads, 60s idle reap — dangerous under load), `newSingleThreadExecutor`, `newScheduledThreadPool`, `newWorkStealingPool`, `newVirtualThreadPerTaskExecutor` (21+).
- `[INFERRED]` `submit()` vs `execute()`? → `execute` takes a `Runnable` and returns void; an exception goes to the thread's uncaught handler. `submit` returns a `Future` and **swallows the exception into the Future** — you only see it when you call `get()`. That silent-swallow behaviour is a real production trap worth mentioning.
- `[INFERRED]` `shutdown()` vs `shutdownNow()`? → Graceful drain vs interrupt-and-return-pending-tasks.
- `[INFERRED]` How does Spring's `@Async` relate? → It's a proxy that submits the method to a `TaskExecutor`. Same caveats: default `SimpleAsyncTaskExecutor` in older setups creates a thread per call — always define your own `ThreadPoolTaskExecutor` bean. And `@Async` is proxy-based, so self-invocation doesn't work (same as `@Transactional`).

---

## 3. Race conditions & `synchronized` — 🔴

**What.** A race condition is when the correctness of the result depends on the *timing* of thread interleaving.

**Why it happens.** `count++` looks atomic but is three bytecodes: read, add, write. Two threads can both read 5, both write 6, and one increment vanishes — a **lost update**.

**How to fix.**
```java
class Counter {
    private int count;
    public synchronized void increment() { count++; }      // method-level: locks `this`
    public int get() { return count; }                      // BUG: not synchronized → visibility issue
}
```
```java
// Block-level — narrower critical section, better throughput
private final Object lock = new Object();
public void increment() {
    synchronized (lock) { count++; }
}
```

**Internal logic.** Every Java object has a **monitor** in its header. `synchronized` compiles to `monitorenter`/`monitorexit`. It gives you **two** guarantees, and naming both is what separates a good answer:
1. **Mutual exclusion** — one thread in the critical section at a time.
2. **Visibility (happens-before)** — everything written before releasing the monitor is visible to the next thread that acquires it. Releasing flushes to main memory; acquiring invalidates the local view.

`synchronized` is **reentrant**: a thread already holding the lock can re-acquire it (a counter increments), so a synchronized method can call another synchronized method on the same object without self-deadlock.

Static `synchronized` locks the **`Class` object**, not the instance — so `synchronized void f()` and `static synchronized void g()` do **not** exclude each other. Common trap.

**Real-world example.**
> "We had a booking service where two requests for the last seat both passed the availability check and both booked. The check-then-act was not atomic. We fixed it at the database level with a conditional update — `UPDATE seats SET status='BOOKED' WHERE id=? AND status='AVAILABLE'` — and checked the affected-row count. Application-level locking wouldn't have worked because we run multiple instances; the only shared source of truth is the DB."

That answer is strong because it recognises **`synchronized` doesn't work across JVMs**, which is the single most important practical limitation in a microservices context.

**Interview Answer.**
> "A race condition is when two threads interleave on shared mutable state and the result depends on timing — the classic case is `count++`, which is read-modify-write, not atomic. `synchronized` fixes it by giving mutual exclusion plus a visibility guarantee via the object's monitor. But in a horizontally-scaled service, `synchronized` only protects one JVM, so for shared state I rely on database-level atomicity — optimistic locking with a version column, or a conditional update — rather than in-process locks."

**Follow-ups**
- `[REAL]` R9: *"How would you handle concurrent employee updates?"* → See the full answer in file 10, Scenario 8. Short form: optimistic locking with `@Version`.
- `[INFERRED]` Is `synchronized` on a getter necessary? → Yes for visibility, unless the field is `volatile` or final. A common half-fix.
- `[INFERRED]` What's the performance cost? → Uncontended locks are cheap (biased/thin locking historically; largely thin-lock CAS now). Contended locks inflate to a heavyweight monitor with OS-level parking, which is expensive. So keep critical sections short.
- `[INFERRED]` Can you synchronize on a `String` literal or `Integer`? → You *can*, and you must not: literals are pooled, so unrelated code can lock the same object. Always lock a private final `Object`.

---

## 4. `volatile` vs `synchronized` vs `Atomic` — 🔴

This three-way distinction is called out by 2026 sources as a differentiator. Get it exact.

| | Guarantees visibility | Guarantees atomicity | Blocks | Use for |
|---|---|---|---|---|
| `volatile` | ✅ | ❌ | No | A **flag** or a reference that is only ever *assigned*, never read-modify-written |
| `synchronized` | ✅ | ✅ | Yes | Compound operations, multi-field invariants |
| `AtomicInteger` etc. | ✅ | ✅ (single variable) | No (CAS spin) | Counters, single-variable updates under contention |

**`volatile` — what it actually does.** It stops the JVM/CPU from caching the variable in a register or core-local cache, and inserts memory barriers so reads/writes go to main memory and aren't reordered around it.

```java
private volatile boolean running = true;      // correct use
public void stop() { running = false; }
public void run() { while (running) { work(); } }   // without volatile this can loop FOREVER
```
Without `volatile`, the JIT can hoist the read out of the loop (it sees no write in this thread) and the loop never terminates. That's a real, reproducible bug and a great thing to describe.

```java
private volatile int count;
public void increment() { count++; }          // STILL BROKEN — ++ is not atomic
```
**This is the question.** `volatile` fixes visibility, not atomicity. If you say only one thing about `volatile`, say this.

**Atomic classes — how they work.** `AtomicInteger.incrementAndGet()` uses **CAS** (compare-and-swap), a single CPU instruction (`LOCK CMPXCHG`): "if the value is still what I read, set it to the new value, else retry." It's a lock-free spin loop — no blocking, no context switch. Great under moderate contention; under *extreme* contention `LongAdder` is better because it stripes across cells and sums on read.

```java
AtomicInteger hits = new AtomicInteger();
hits.incrementAndGet();
hits.updateAndGet(v -> v * 2);
hits.compareAndSet(expected, newValue);

AtomicReference<Config> config = new AtomicReference<>(initial);
config.updateAndGet(c -> c.withTimeout(5000));
```

**The ABA problem** `[INFERRED]`, if pushed: a value changes A→B→A between your read and your CAS, so the CAS succeeds even though state changed. `AtomicStampedReference` adds a version stamp. Name-drop only.

**Real-world example.**
> "We had a metrics counter incremented on every request. It started as `volatile int` and the numbers were consistently low under load — classic lost updates. Swapping to `AtomicLong` fixed it without adding a lock on the hot path."

**Interview Answer.**
> "`volatile` guarantees visibility and ordering but not atomicity — so it's right for a flag like a shutdown signal, and wrong for a counter, because `++` is read-modify-write. `synchronized` gives both visibility and atomicity but blocks, so it's for compound operations spanning multiple fields. Atomic classes give both for a single variable without blocking, using a CAS retry loop — that's what I'd use for a counter."

---

## 5. Deadlock — 🔴

**What.** Two or more threads each holding a lock the other needs, so none can proceed.

**Why (Coffman conditions).** Mutual exclusion + hold-and-wait + no preemption + circular wait. Break **any one** and deadlock is impossible — that framing is the answer to "how do you prevent it."

**How it looks.**
```java
// Thread 1: transfer(A, B)      Thread 2: transfer(B, A)
void transfer(Account from, Account to, BigDecimal amt) {
    synchronized (from) {
        synchronized (to) {   // T1 holds A wants B; T2 holds B wants A → deadlock
            from.debit(amt); to.credit(amt);
        }
    }
}
```

**The fix — lock ordering (breaks circular wait):**
```java
void transfer(Account from, Account to, BigDecimal amt) {
    Account first  = from.getId() < to.getId() ? from : to;
    Account second = from.getId() < to.getId() ? to   : from;
    synchronized (first) {
        synchronized (second) { from.debit(amt); to.credit(amt); }
    }
}
```

**Other prevention strategies:** acquire with a **timeout** (`ReentrantLock.tryLock(1, SECONDS)` — breaks hold-and-wait), reduce lock scope, or avoid locks entirely with immutable objects and atomic DB operations.

**How to detect it in production** — this is the part that impresses:
> "Take a thread dump with `jstack <pid>` or `jcmd <pid> Thread.print`. The JVM detects monitor deadlocks itself and prints a `Found one Java-level deadlock` section naming both threads and the locks. If it's a database deadlock instead, the DB usually kills one transaction as a victim and you'll see a deadlock error in the app logs plus entries in the DB's deadlock log."

**Related terms** 🟡 — one line each:
- **Livelock** — threads are active but keep responding to each other and make no progress (two people stepping aside in a corridor).
- **Starvation** — a thread never gets the lock because others keep winning it.

**Interview Answer.**
> "Deadlock is a circular wait on locks. It needs four conditions — mutual exclusion, hold-and-wait, no preemption, circular wait — and breaking any one prevents it. The practical technique I'd use is a consistent global lock ordering, for example always locking accounts by ascending ID in a transfer, or using `tryLock` with a timeout so a thread backs off instead of waiting forever. To diagnose one I'd take a thread dump with `jstack`; the JVM reports Java-level deadlocks explicitly."

---

## 6. `wait` / `notify` and the producer-consumer — 🟠

Its interview form is usually **"print even and odd numbers using two threads"** (on the LinkedIn 2026 checklist) or the classic bounded buffer.

```java
class EvenOdd {
    private int n = 1;
    private final int max = 10;
    private final Object lock = new Object();

    void printOdd() {
        synchronized (lock) {
            while (n <= max) {
                while (n % 2 == 0) lock.wait();      // ALWAYS wait in a while loop
                System.out.println("odd  " + n++);
                lock.notifyAll();
            }
        }
    }
    void printEven() { /* mirror: while (n % 2 != 0) lock.wait(); */ }
}
```

**Three rules you must state:**
1. `wait`/`notify` must be called **inside** a `synchronized` block on the same object, or you get `IllegalMonitorStateException`.
2. Always wait in a **`while` loop**, never an `if` — because of *spurious wakeups* and because another thread may have changed the condition between `notify` and reacquiring the lock.
3. Prefer `notifyAll()` over `notify()` unless you can prove all waiters are interchangeable — `notify()` can wake the wrong thread and stall the system.

**The modern answer** — say this too:
> "In real code I'd use a `BlockingQueue` instead. `ArrayBlockingQueue` gives me the whole producer-consumer pattern with bounded back-pressure in two lines — `put()` blocks when full, `take()` blocks when empty — and I never touch `wait`/`notify`."

---

## 7. `ReentrantLock` vs `synchronized` — 🟠

| | `synchronized` | `ReentrantLock` |
|---|---|---|
| Syntax | Keyword, auto-release | Explicit `lock()` / `unlock()` in `finally` |
| Timeout | No | `tryLock(timeout)` |
| Interruptible | No | `lockInterruptibly()` |
| Fairness | No (barging) | Optional FIFO fairness |
| Condition vars | One implicit wait-set | Multiple `Condition`s (e.g. notFull / notEmpty separately) |
| Release | Automatic, even on exception | **You must** `unlock()` in `finally` |

```java
private final ReentrantLock lock = new ReentrantLock();
if (lock.tryLock(1, TimeUnit.SECONDS)) {
    try { doWork(); } finally { lock.unlock(); }   // finally is mandatory
} else {
    // back off instead of blocking forever — this is deadlock avoidance
}
```
**Answer:** "I default to `synchronized` because it's simpler and can't leak a lock. I reach for `ReentrantLock` when I need a timeout, interruptibility, fairness, or multiple condition queues." Also mention `ReadWriteLock` for read-heavy shared state.

---

## 8. `CompletableFuture` — 🟠 (`Future` vs `CompletableFuture` is on the 2026 LinkedIn checklist)

**What.** A `Future` you can compose, chain, and complete — with callbacks instead of blocking.

**Why.** `Future.get()` **blocks**. With three independent service calls, `Future` forces you to block on each in turn. `CompletableFuture` lets you fan out, run them concurrently, and combine the results without tying up the caller.

```java
CompletableFuture<User>    user   = CompletableFuture.supplyAsync(() -> userClient.get(id), pool);
CompletableFuture<Orders>  orders = CompletableFuture.supplyAsync(() -> orderClient.get(id), pool);

CompletableFuture<Profile> profile = user.thenCombine(orders, Profile::new)
    .orTimeout(3, TimeUnit.SECONDS)                       // Java 9+
    .exceptionally(ex -> { log.error("profile failed", ex); return Profile.empty(); });
```

| Method | Purpose |
|---|---|
| `supplyAsync` / `runAsync` | Start async work (returns a value / returns void) |
| `thenApply` | Transform the result (sync function) |
| `thenCompose` | Chain another CompletableFuture — the `flatMap` of futures |
| `thenCombine` | Merge two independent futures |
| `allOf` / `anyOf` | Wait for all / first |
| `exceptionally` / `handle` | Error recovery |
| `orTimeout` (9+) | Fail after a duration |

**Internal logic.** Defaults to the **common ForkJoinPool** — shared JVM-wide. For blocking I/O **always pass your own executor**, or you'll starve the pool that parallel streams and other libraries also use. That single sentence is the best thing you can say about `CompletableFuture`.

**Real-world example.**
> "Our product-detail endpoint called inventory, pricing, and reviews sequentially — about 600 ms total. They're independent, so I fanned them out with `supplyAsync` on a dedicated executor and combined with `allOf`. Latency dropped to roughly the slowest call, about 250 ms. I added `orTimeout` plus `exceptionally` so a slow reviews service degrades to an empty reviews section instead of failing the page."

**Follow-up** `[INFERRED]`: *`thenApply` vs `thenCompose`?* → `thenApply` maps `T → U`; if your function itself returns a `CompletableFuture<U>` you'd get `CompletableFuture<CompletableFuture<U>>`. `thenCompose` flattens it. Exactly `map` vs `flatMap`.

---

## 9. Java Memory Model — 🟡 (know the phrase and what it buys you)

> "The JMM defines when a write by one thread becomes visible to another. Without it, the compiler, JIT, and CPU are all free to reorder and cache, so there's no guarantee another thread ever sees your write. The core concept is **happens-before**: if action A happens-before B, then A's effects are visible to B. The relationships I rely on are: releasing a monitor happens-before acquiring it; a `volatile` write happens-before a subsequent `volatile` read; `Thread.start()` happens-before everything in that thread; everything in a thread happens-before another thread's successful `join()`; and `final` fields are safely published after construction."

That's the whole answer at your level. Do not go further.

---

## 10. `ThreadLocal` — 🟡 (matters mainly because of the leak)

**What.** Per-thread storage — each thread sees its own value.
**Why it's used.** Spring stores the `SecurityContext` and the transaction's `EntityManager` in ThreadLocals, so any code in the request can reach them without parameter-passing.

**The trap, which is the actual interview point:**
> "In a thread pool, threads are reused. If you set a ThreadLocal and don't `remove()` it, the value survives into the next request handled by that thread — that's both a **memory leak** and a **security bug**, because request B can read request A's user. Anything setting a ThreadLocal must clear it in a `finally`. This is also why `SecurityContextHolder` doesn't propagate to threads you spawn yourself — including inside `@Async` or a parallel stream — which is a classic 'JWT is valid but I get 403' cause."

That connects directly to Scenario 5 in file 10.

---

## 11. The utility classes — 🟡 one line each, don't go deeper

| Class | One-liner |
|---|---|
| `CountDownLatch` | Wait for N tasks to finish. **One-shot** — cannot be reset |
| `CyclicBarrier` | N threads wait for each other at a barrier. **Reusable** |
| `Semaphore` | N permits — throttle concurrent access to a limited resource (e.g. 5 concurrent calls to a rate-limited API) |
| `BlockingQueue` | Producer-consumer with built-in blocking and back-pressure |
| `CopyOnWriteArrayList` | Read-heavy, write-rare lists (e.g. listener registries). Every write copies the array |
| `ConcurrentHashMap` | See file 02 §2. Java 8+: CAS on empty bins, `synchronized` on the bin head |

`[INFERRED]` *`CountDownLatch` vs `CyclicBarrier`?* → One-shot vs reusable; latch waits *for* others without participating, barrier is mutual among the participants.

---

## The one-minute concurrency summary you should be able to deliver

> "At my level, most of the concurrency I deal with is implicit: the server gives every request its own thread, so my job is to make sure shared state is either immutable or properly synchronised — and in practice, to make sure my beans are stateless, because a Spring singleton is shared across all request threads. Where I've done explicit concurrency, it's been an `ExecutorService` with a bounded queue for batch work, or `CompletableFuture` to parallelise independent downstream calls. For shared state across instances I don't use Java locks at all — I use the database, with optimistic locking or a conditional update, because `synchronized` only protects a single JVM."

That paragraph is honest for 1–2 YOE, demonstrably practical, and it pre-empts half the follow-ups.
