# 11 — Output Questions & Interview Follow-Up Trees

Two halves. Part A is the "what does this print" bank — service companies love these, and 2026 sources confirm output-prediction questions are a service-company staple. Part B is the follow-up trees, which train you for the *conversation* rather than isolated answers.

---

# PART A — Output Questions

Format: **Code → Output → Step-by-step reasoning → Concept tested.**

---

## String & memory

### O1
```java
String a = "java";
String b = "java";
String c = new String("java");
String d = c.intern();

System.out.println(a == b);
System.out.println(a == c);
System.out.println(a.equals(c));
System.out.println(a == d);
```
**Output:** `true` `false` `true` `true`

**Reasoning.** `a` and `b` are literals — the compiler puts one `"java"` in the string pool and both reference it, so `==` is true. `new String("java")` *explicitly* allocates a separate heap object, so `a == c` is false even though the characters match. `equals` compares content, so it's true. `intern()` returns the canonical pooled instance, which is the same object `a` points to.

**Concept tested:** String pool, `==` (reference) vs `equals` (content), `intern()`.

---

### O2
```java
String s1 = "ja" + "va";
String part = "ja";
String s2 = part + "va";

System.out.println(s1 == "java");
System.out.println(s2 == "java");
```
**Output:** `true` `false`

**Reasoning.** `"ja" + "va"` is a constant expression — both operands are compile-time constants, so `javac` folds it into the literal `"java"` and pools it. `part + "va"` involves a non-constant variable, so the concatenation happens **at runtime** and produces a fresh heap object that isn't pooled.

**Concept tested:** compile-time constant folding vs runtime concatenation.
**Trap:** declaring `part` as `final String part = "ja"` would make `s2 == "java"` **true**, because a `final` local initialised with a literal *is* a compile-time constant. Great follow-up.

---

### O3
```java
String s = "hello";
s.toUpperCase();
System.out.println(s);

StringBuilder sb = new StringBuilder("hello");
sb.append(" world");
System.out.println(sb);
```
**Output:** `hello` and `hello world`

**Reasoning.** `String` is immutable — `toUpperCase()` returns a **new** string and the return value is discarded. `StringBuilder` is mutable, so `append` modifies the object in place.

**Concept tested:** immutability; methods that return new objects vs mutate.

---

### O4
```java
StringBuilder a = new StringBuilder("test");
StringBuilder b = new StringBuilder("test");
System.out.println(a.equals(b));
System.out.println(a.toString().equals(b.toString()));
```
**Output:** `false` `true`

**Reasoning.** `StringBuilder` **does not override `equals`**, so it falls back to `Object.equals`, which is reference comparison — two different objects. Converting to `String` gives you `String.equals`, which compares content.

**Concept tested:** not every class overrides `equals`; know which do.

---

## Wrappers & numbers

### O5
```java
Integer a = 127, b = 127;
Integer c = 128, d = 128;
System.out.println(a == b);
System.out.println(c == d);
System.out.println(c.equals(d));
```
**Output:** `true` `false` `true`

**Reasoning.** Autoboxing uses `Integer.valueOf`, which returns cached instances for **-128 to 127**. Inside that range both references point to the same cached object. Outside it, each boxing creates a new object, so `==` compares different references. `equals` compares values and is true either way.

**Concept tested:** Integer cache, autoboxing, never comparing boxed types with `==`.

---

### O6
```java
System.out.println(0.1 + 0.2);
System.out.println(0.1 + 0.2 == 0.3);
```
**Output:** `0.30000000000000004` and `false`

**Reasoning.** `double` is IEEE-754 binary floating point. 0.1 and 0.2 have no exact binary representation, so the sum carries a tiny error.

**Concept tested:** floating-point precision. **The follow-up you must land:** *"So how do you handle money?"* → **`BigDecimal`, constructed from a `String`** (`new BigDecimal("0.1")`, never `new BigDecimal(0.1)` which inherits the same error), and compared with `compareTo`, not `equals` — because `equals` also compares scale, so `1.0` and `1.00` are not `equals` but do `compareTo == 0`.

---

### O7
```java
int i = 0;
i = i++;
System.out.println(i);

int j = 0;
j = ++j;
System.out.println(j);
```
**Output:** `0` and `1`

**Reasoning.** `i++` is post-increment: it pushes the **old** value (0), then increments `i` to 1, then the assignment overwrites `i` with the pushed 0. `++j` pre-increments to 1 and evaluates to 1, so the assignment writes 1.

**Concept tested:** evaluation order of post-increment in an assignment to itself.

---

### O8
```java
System.out.println('a' + 1);
System.out.println((char) ('a' + 1));
System.out.println("" + 'a' + 1);
System.out.println('a' + 1 + "");
```
**Output:** `98`, `b`, `a1`, `98`

**Reasoning.** `char` promotes to `int` in arithmetic, so `'a' + 1` is `97 + 1 = 98`. Casting back to `char` gives `'b'`. In `"" + 'a' + 1`, evaluation is left-to-right: `"" + 'a'` is the String `"a"`, then `+ 1` appends `"1"`. In `'a' + 1 + ""`, the first `+` is arithmetic (98), then the String append gives `"98"`.

**Concept tested:** numeric promotion, left-to-right `+` associativity, String concatenation.

---

## Collections

### O9 — the one that catches almost everyone
```java
List<Integer> list = new ArrayList<>(List.of(10, 20, 30));
list.remove(1);
System.out.println(list);

List<Integer> list2 = new ArrayList<>(List.of(10, 20, 30));
list2.remove(Integer.valueOf(10));
System.out.println(list2);
```
**Output:** `[10, 30]` and `[20, 30]`

**Reasoning.** `List` has two overloads: `remove(int index)` and `remove(Object o)`. A literal `1` is an `int`, so the compiler picks the **index** version and removes the element at index 1. Wrapping in `Integer.valueOf(10)` selects the **object** version and removes the value 10.

**Concept tested:** overload resolution with autoboxing; a genuine production bug source.

---

### O10 — the ConcurrentModificationException that *doesn't* throw
```java
List<String> a = new ArrayList<>(List.of("x", "y", "z"));
for (String s : a) { if (s.equals("y")) a.remove(s); }
System.out.println(a);                       // ← line 1

List<String> b = new ArrayList<>(List.of("x", "y", "z"));
for (String s : b) { if (s.equals("x")) b.remove(s); }   // ← line 2
```
**Output:** line 1 prints `[x, z]` with **no exception**. Line 2 **throws `ConcurrentModificationException`**.

**Reasoning.** The enhanced for loop uses an `Iterator`. After removing the second-to-last element, `size` becomes 2 and `cursor` is 2, so `hasNext()` — which is `cursor != size` — returns false and the loop exits **without ever calling `next()`**. The `modCount` check lives inside `next()`, so it never runs. Removing an earlier element leaves `cursor != size`, `next()` is called, the modCount check fires, and it throws.

**Concept tested:** fail-fast iterators are a **best-effort bug detector, not a guarantee** — which is exactly why you must not rely on the exception to catch this mistake. Correct approach: `list.removeIf(...)` or `iterator.remove()`.

This is the best output question in this file. If you can explain it, you understand fail-fast properly.

---

### O11
```java
Map<String, Integer> map = new HashMap<>();
map.put("a", 1);
System.out.println(map.get("b"));

int x = map.get("b");
```
**Output:** `null`, then a **`NullPointerException`**.

**Reasoning.** `get` on a missing key returns `null`. Assigning to a primitive `int` triggers auto-unboxing — `null.intValue()` — which NPEs. The stack trace points at the assignment line with no obvious null in sight, which makes it confusing in real code.

**Concept tested:** auto-unboxing NPE. **Fix:** `map.getOrDefault("b", 0)`.

---

### O12
```java
class Point {
    int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }
    @Override public boolean equals(Object o) {
        return o instanceof Point p && p.x == x && p.y == y;
    }
    // hashCode NOT overridden
}
Set<Point> set = new HashSet<>();
set.add(new Point(1, 1));
set.add(new Point(1, 1));
System.out.println(set.size());
System.out.println(set.contains(new Point(1, 1)));
```
**Output:** `2` and `false`

**Reasoning.** `equals` was overridden but `hashCode` wasn't, so the two equal points get different identity hash codes and land in **different buckets**. `HashSet` only compares with `equals` *within* a bucket, so it never notices they're equal. `contains` hashes the probe to a third bucket and finds nothing.

**Concept tested:** the `equals`/`hashCode` contract — this is the practical demonstration of why it matters.

---

### O13
```java
List<String> list = Arrays.asList("a", "b", "c");
list.set(0, "z");
System.out.println(list);
list.add("d");
```
**Output:** `[z, b, c]`, then **`UnsupportedOperationException`**.

**Reasoning.** `Arrays.asList` returns a **fixed-size** view backed by the original array. `set` writes through to the array and works; `add` would change the size and is unsupported. Note the distinction from `List.of(...)`, which is **fully immutable** — `set` throws too.

**Concept tested:** fixed-size vs immutable vs mutable lists.

---

## OOP & inheritance

### O14 — fields are not polymorphic
```java
class Parent {
    String name = "parent";
    String whoAmI() { return "Parent"; }
}
class Child extends Parent {
    String name = "child";
    @Override String whoAmI() { return "Child"; }
}
Parent p = new Child();
System.out.println(p.name);
System.out.println(p.whoAmI());
```
**Output:** `parent` and `Child`

**Reasoning.** **Methods** are dispatched on the runtime type (dynamic binding via the vtable) → `Child`. **Fields** are resolved at compile time from the *reference* type → `Parent.name`. Fields are hidden, never overridden.

**Concept tested:** dynamic method dispatch vs static field binding.

---

### O15 — initialisation order
```java
class A {
    static { System.out.print("1 "); }
    { System.out.print("2 "); }
    A() { System.out.print("3 "); }
}
class B extends A {
    static { System.out.print("4 "); }
    { System.out.print("5 "); }
    B() { System.out.print("6 "); }
}
new B();
new B();
```
**Output:** `1 4 2 3 5 6 2 3 5 6`

**Reasoning.** Class loading runs **static** initialisers once, superclass first: `1`, then `4`. Then instantiation: `B()` implicitly calls `super()`, so A's instance initialiser (`2`) runs, then A's constructor body (`3`), then B's instance initialiser (`5`), then B's constructor body (`6`). The second `new B()` repeats only the instance part — statics don't run again.

**Concept tested:** static vs instance initialisation order, and that statics run once per class load.

---

### O16 — method hiding `[REAL]` R1 asked about method hiding
```java
class Parent { static String greet() { return "Parent"; } }
class Child extends Parent { static String greet() { return "Child"; } }

Parent p = new Child();
System.out.println(p.greet());
```
**Output:** `Parent`

**Reasoning.** Static methods are **not** polymorphic. `p.greet()` compiles to `invokestatic` bound to the **reference type** `Parent` at compile time. This is method *hiding*, not overriding. (Most IDEs warn you to write `Parent.greet()` instead, precisely because the instance-style call is misleading.)

**Concept tested:** static binding; the word **"hiding"**.

---

### O17 — overload resolution with `null`
```java
static void m(String s) { System.out.println("String"); }
static void m(Object o) { System.out.println("Object"); }
m(null);
```
**Output:** `String`

**Reasoning.** With `null`, the compiler picks the **most specific** applicable overload. `String` is a subtype of `Object`, so it's more specific and wins.

**Follow-up:** if you add `static void m(Integer i)`, the call becomes a **compile error** — `String` and `Integer` are unrelated, so neither is more specific and the reference is ambiguous. Fix with an explicit cast: `m((String) null)`.

**Concept tested:** compile-time overload resolution rules.

---

### O18 — widening beats boxing
```java
static void f(long x)    { System.out.println("long"); }
static void f(Integer x) { System.out.println("Integer"); }
static void f(Object x)  { System.out.println("Object"); }
f(5);
```
**Output:** `long`

**Reasoning.** Overload resolution runs in phases. Phase 1 tries to match **without** boxing or varargs, allowing widening primitive conversion — `int → long` succeeds there, so it never reaches the boxing phase. Boxing is only considered if phase 1 finds nothing.

**Concept tested:** the phased overload-resolution algorithm. A genuinely hard one; getting it right is a strong signal.

---

## Exceptions

### O19
```java
static int f() {
    try { return 1; }
    finally { return 2; }
}
static int g() {
    int x = 1;
    try { return x; }
    finally { x = 2; }
}
System.out.println(f());
System.out.println(g());
```
**Output:** `2` and `1`

**Reasoning.** In `f`, `finally` executes a `return`, which **replaces** the try block's return value (and would swallow an exception too). In `g`, `return x` evaluates `x` and stores the value **before** `finally` runs; modifying the variable afterwards doesn't change the already-captured return value.

**Concept tested:** `finally` semantics; why returning from `finally` is banned by every static analyser.

---

### O20
```java
try {
    System.out.print("A ");
    throw new RuntimeException("boom");
} catch (RuntimeException e) {
    System.out.print("B ");
    return;                          // inside a method
} finally {
    System.out.print("C ");
}
```
**Output:** `A B C`

**Reasoning.** `finally` runs even when the `catch` block returns — the return is held pending, `finally` executes, then the method returns. `finally` is skipped only on `System.exit()`, a JVM crash, or the thread being killed.

**Concept tested:** `finally` guarantees.

---

## Java 8 / Streams

### O21
```java
List<String> list = List.of("a", "bb", "ccc");
Stream<String> s = list.stream()
        .filter(x -> { System.out.print("f" + x + " "); return x.length() > 1; })
        .map(x -> { System.out.print("m" + x + " "); return x.toUpperCase(); });
System.out.println("nothing yet");
System.out.println(s.findFirst().get());
```
**Output:** `nothing yet` then `fa fbb mbb BB`

**Reasoning.** Intermediate operations are **lazy** — building the pipeline prints nothing. `findFirst()` is a short-circuiting terminal operation that pulls elements **one at a time through the whole pipeline**: `"a"` is filtered out, `"bb"` passes and is mapped, and `findFirst` stops immediately. `"ccc"` is never touched.

**Concept tested:** laziness, element-at-a-time processing, short-circuiting.

---

### O22
```java
Stream<String> stream = List.of("a", "b").stream();
System.out.println(stream.count());
System.out.println(stream.count());
```
**Output:** `2`, then **`IllegalStateException: stream has already been operated upon or closed`**

**Reasoning.** A stream is single-use. Once a terminal operation runs, the stream is consumed. To reuse, create a new stream from the source or use a `Supplier<Stream<T>>`.

**Concept tested:** stream lifecycle.

---

### O23
```java
String cached = "cached";
System.out.println(Optional.of(cached).orElse(expensive()));
System.out.println(Optional.of(cached).orElseGet(() -> expensive()));

static String expensive() { System.out.print("[ran] "); return "computed"; }
```
**Output:** `[ran] cached` then `cached`

**Reasoning.** `orElse` takes a **value**, so the argument is evaluated **before** the call regardless of whether the Optional is present. `orElseGet` takes a `Supplier`, invoked only when empty.

**Concept tested:** eager argument evaluation vs lazy supplier. **Practical impact:** with `orElse(repository.findDefault())` you hit the database on every call even when the value is present.

---

### O24
```java
Map<String, Integer> m = new HashMap<>();
m.put("a", 1);
System.out.println(m.merge("a", 10, Integer::sum));
System.out.println(m.merge("b", 10, Integer::sum));
System.out.println(m);
```
**Output:** `11`, `10`, `{a=11, b=10}`

**Reasoning.** `merge(key, value, fn)`: if the key is absent (or mapped to null) it puts `value`; otherwise it applies `fn(oldValue, value)` and stores the result. It's the idiomatic one-liner for frequency counting.

**Concept tested:** modern `Map` default methods (`merge`, `compute`, `computeIfAbsent`, `getOrDefault`, `putIfAbsent`).

---

## Concurrency

### O25
```java
Runnable r = () -> System.out.println(Thread.currentThread().getName());
Thread t = new Thread(r, "worker");
t.run();      // ← note: run(), not start()
t.start();
```
**Output:** `main` then `worker`

**Reasoning.** `run()` is an ordinary method call — it executes on the **calling** thread, `main`, with no concurrency whatsoever. `start()` asks the JVM for a new OS thread which then invokes `run()`.

**Concept tested:** `run()` vs `start()` — the most common threading trap.

---

### O26
```java
class Counter {
    private int count = 0;
    public void inc() { count++; }
    public int get() { return count; }
}
// 1000 threads each calling inc() once, then get()
```
**Output:** some number **≤ 1000**, non-deterministic — commonly 970-ish, occasionally exactly 1000.

**Reasoning.** `count++` is read-modify-write, three separate bytecode operations. Two threads can read the same value and both write back the same increment, losing one. Marking `count` **`volatile` does not fix this** — volatile guarantees visibility, not atomicity. Correct fixes: `synchronized`, or `AtomicInteger`.

**Concept tested:** race condition; the volatile-vs-atomicity distinction.

---

# PART B — Interview Follow-Up Trees

Real interviews are **ladders**, not lists. The first question is a doorway; the follow-ups are the actual assessment. Practise walking down each of these out loud until you can go four levels deep without stalling.

---

## Tree 1 — HashMap (the archetype) 🔴
Full version in **file 02 §2**. Reproduced here as the model:
```
What is a HashMap?
 └─> How does it work internally?                             [REAL] R11
      ├─> What happens on a collision?
      │    └─> What changed in Java 8?                (treeification)
      │         └─> Why threshold 8? Why capacity 64?
      ├─> What happens during resize?
      │    └─> Why is capacity always a power of 2?   (hash & (n-1) vs modulo)
      ├─> Why do equals() and hashCode() matter here?
      │    └─> What if I mutate a key after inserting it?      (unreachable entry)
      │         └─> So what makes a good HashMap key?          (immutable, well-distributed)
      └─> HashMap vs Hashtable?                                [REAL] R1, R9
           └─> HashMap vs ConcurrentHashMap?
                └─> How does CHM avoid locking the whole map?  (CAS + per-bin sync)
                     └─> Why does CHM disallow null keys?      (get()==null ambiguity)
```

## Tree 2 — Java 8 Streams 🔴
```
What are the Java 8 features?                                  [REAL] R1, R5, R7, R11
 └─> Explain the Stream API
      ├─> Intermediate vs terminal operations?                 [REAL] R1
      │    └─> What does "lazy" mean? Prove it
      │         └─> Which intermediate ops are stateful?       (sorted, distinct)
      ├─> map vs flatMap?                                      [REAL] R7
      │    └─> Give me a case where you needed flatMap
      ├─> Write: group employees by department
      │    └─> Now count per department            (Collectors.counting)
      │         └─> Now the highest paid per department  (maxBy + collectingAndThen)
      │              └─> Now second highest per department
      ├─> reduce vs collect?
      │    └─> Why must the accumulator be associative?        (parallel splitting)
      └─> Would you use parallelStream here?
           └─> When is it harmful?                  (I/O, shared state, common pool)
```

## Tree 3 — Spring Boot startup 🔴
```
What is @SpringBootApplication?                                [REAL] R5, R11
 └─> What three annotations does it combine?
      └─> What does @EnableAutoConfiguration actually do?
           └─> Where does the list of auto-configurations come from?
                (Boot 3: META-INF/spring/...AutoConfiguration.imports; Boot 2: spring.factories)
                └─> How does Boot decide which ones to apply?  (@Conditional*)
                     └─> How do your own beans override them?  (@ConditionalOnMissingBean)
                          └─> A bean isn't being created — how do you debug it?
                               (--debug → Condition Evaluation Report)
 └─> What happens when the application starts? (the 12-step flow, file 05 §2)
      └─> Where does the embedded Tomcat come from?
           └─> How would you switch to Jetty?
```

## Tree 4 — `@Transactional` 🔴
```
What is @Transactional?
 └─> How does it work internally?
      └─> AOP proxy → TransactionInterceptor → PlatformTransactionManager
           └─> What if a method calls another @Transactional method in the same class?
                (self-invocation → proxy bypassed → NO transaction)
                └─> How would you fix it?
 └─> Does it roll back on every exception?
      └─> NO — unchecked only by default
           └─> How do you make it roll back on a checked exception?  (rollbackFor)
                └─> What if you catch the exception inside the method?
                     (rollback-only already set → UnexpectedRollbackException)
 └─> What is propagation?
      └─> REQUIRED vs REQUIRES_NEW — give a real use case
           └─> What's the risk of REQUIRES_NEW?    (a second connection from the pool)
 └─> What is isolation?
      └─> Dirty vs non-repeatable vs phantom read — define each
           └─> Which level does your database default to?
                └─> Would you raise it to fix a concurrency bug?
                     (usually no — optimistic locking instead)
```

## Tree 5 — JPA / Hibernate 🔴
```
What is Hibernate and how does it work?                        [REAL] R9
 └─> JPA vs Hibernate?
 └─> What's the persistence context?
      └─> What are the entity states?
           └─> If I load an entity and change a field without calling save, what happens?
                (dirty checking → UPDATE at flush)
                └─> When does flush actually happen?
                     └─> flush vs commit?
 └─> Lazy vs eager loading?
      └─> What's the default for @OneToMany? For @ManyToOne?
           └─> What's a LazyInitializationException and how do you fix it properly?
                └─> Why is open-session-in-view an anti-pattern?
 └─> What's the N+1 problem?
      └─> How do you detect it?
           └─> How do you fix it?         (JOIN FETCH / @EntityGraph / @BatchSize / DTO projection)
                └─> Why not just make it EAGER?
                     └─> What's MultipleBagFetchException?
```

## Tree 6 — REST 🔴
```
What is REST?
 └─> What are the HTTP methods and when do you use each?       [REAL] R3
      └─> What does idempotent mean?                           [REAL] R3
           └─> Is PATCH idempotent?      (not inherently — depends on the payload)
                └─> Why does idempotency matter?   (safe retries)
                     └─> How do you make POST idempotent?      (idempotency key + unique constraint)
 └─> Which status codes do you use?
      └─> What's 204?                                          [REAL] R1
      └─> 401 vs 403?
           └─> A user has a valid token and still gets 403 — what do you check?
 └─> How do you handle validation errors?
      └─> How do you handle exceptions globally?               [REAL] R4
           └─> What if the exception is thrown in a filter?
                (bypasses @ControllerAdvice → AuthenticationEntryPoint)
```

## Tree 7 — Security / JWT 🔴
Full version in **file 06 Part B §8**.
```
How does JWT work?                                             [REAL] R1
 └─> What's inside it? → Is it encrypted? → What stops tampering?
      └─> HS256 vs RS256 → which for microservices, and why?
 └─> Where is it validated? → OncePerRequestFilter → SecurityContextHolder
      └─> Why is SecurityContextHolder a ThreadLocal, and what breaks because of that?
 └─> How do you log out with a stateless token?
      └─> Access + refresh token → where should refresh logic live?   [REAL] R1
```

## Tree 8 — Microservices 🔴
```
Explain microservices                                          [REAL] R3, R9
 └─> Monolith vs microservices — when would you NOT use microservices?
 └─> How do services communicate?                              [REAL] R4
      └─> Sync or async — how do you decide?
           └─> What is RestTemplate? Why Feign instead?        [REAL] R4
                └─> What timeouts have you configured?
 └─> How does a service find another service?      (Eureka / K8s DNS)
 └─> What happens when Service B is down?
      └─> What is a circuit breaker? What are its states?
           └─> Retry as well? For which operations?  (idempotent only, backoff + jitter)
                └─> Where does the timeout fit relative to the others?
 └─> How do transactions work across services?
      └─> What is Saga?                                        [REAL] R3
           └─> Choreography vs orchestration?
                └─> What if the DB commits but the event isn't published?  (outbox)
```

## Tree 9 — Exceptions
```
Explain exception handling in Java
 └─> Checked vs unchecked — which do you throw in a service, and why?
      └─> Can you override a method and throw a broader checked exception?  (no)
 └─> try-catch vs try-with-resources                           [REAL] R7
      └─> What happens if both the body and close() throw?     (suppressed exceptions)
 └─> Write a custom exception                                  [REAL] R4
      └─> Extend Exception or RuntimeException? Why?
           └─> How does it reach the client as a proper HTTP status?
                └─> @RestControllerAdvice — show me
```

## Tree 10 — Collections
```
Explain the Collections framework
 └─> ArrayList vs LinkedList — which do you actually use, and why?
      └─> Why is ArrayList faster in practice despite O(n) insertion? (cache locality, no node objects)
           └─> How does ArrayList grow?              (1.5×, Arrays.copyOf)
 └─> HashSet vs TreeSet vs LinkedHashSet?
      └─> How is HashSet implemented?                (a HashMap with a dummy value)
 └─> Comparable vs Comparator?
      └─> What if compareTo is inconsistent with equals?  (TreeSet uses compareTo — BigDecimal case)
 └─> What is a fail-fast iterator?
      └─> Show me code that throws ConcurrentModificationException
           └─> Is it guaranteed to throw?            (no — see O10)
                └─> How do you remove correctly during iteration?
```

---

## How to practise these trees

1. **Cover the page.** Say the top question's answer out loud, then predict the follow-up before revealing it.
2. **Go until you can't.** Wherever you stall is exactly what to study next — that's the point of the tree structure.
3. **Time yourself.** Each node should take 30–60 seconds. If you talk for three minutes on node one, the interviewer never gets to see the depth you do have.
4. **Practise the honest exit.** When you genuinely hit your limit: *"I haven't worked at that level — my understanding stops at X. My guess would be Y, but I'd want to verify it."* That is a **good** answer. Bluffing past your limit is the fastest way to lose an interviewer's trust, and they will keep pushing until they find the edge — finding it gracefully is the goal, not avoiding it.
