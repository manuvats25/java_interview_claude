# 03 — Java 8+ and Modern Java

**This is your highest-frequency file.** Java 8 appeared in 7 of the 16 dated interview reports — more than any other topic — and it's usually the *live coding* portion, not just theory.

---

## Priority map

| Topic | Priority | Evidence |
|---|---|---|
| Stream API: `filter`/`map`/`collect` | 🔴 | `[REAL]` R2, R4, R7, R11 — asked as coding tasks |
| `Collectors.groupingBy` + downstream collectors | 🔴 | The #1 stream coding pattern in 2026 sources |
| Functional interfaces (the big 4) | 🔴 | `[REAL]` R5 "standard predefined functional interfaces", R11 |
| Lambda expressions | 🔴 | `[REAL]` R7, R11 |
| Intermediate vs terminal operations + laziness | 🔴 | `[REAL]` R1 asked "intermediate operations in Streams" verbatim |
| `map` vs `flatMap` | 🔴 | `[REAL]` R7 asked verbatim |
| Method references | 🟠 | `[REAL]` R1, R11 |
| `Optional` | 🟠 | `[REAL]` R11 |
| `default` / `static` interface methods | 🟠 | `[REAL]` R1, R7 |
| `reduce` | 🟠 | Standard follow-up |
| Records (Java 16/17) | 🟠 | `[REAL]` R13 (Java 17 asked); rising |
| Sealed classes | 🟡 | `[REAL]` R13, but 5–8 YOE |
| Pattern matching for `instanceof` / `switch` | 🟡 | Rising, easy win |
| Text blocks | 🟡 | Trivial, 1 line |
| Virtual threads (21) | 🟡 | Conceptual awareness only |
| `parallelStream` | 🟡 | Know the trap, don't advocate it |
| Stream internals (`Spliterator`, `Collector` SPI) | 🟢 | Senior trivia |
| Custom collectors | 🟢 | Skip |

---

## Part 1 — Lambdas and Functional Interfaces

### What is a lambda? — 🔴
> "A lambda is an anonymous function — a compact way to provide the implementation of a **functional interface**, which is any interface with exactly one abstract method. It removed the anonymous-inner-class boilerplate and let us pass behaviour as an argument."

**Internal logic — worth 30 extra seconds if they probe:** a lambda is *not* compiled to an anonymous inner class. `javac` emits an `invokedynamic` instruction; at first execution, `LambdaMetafactory` spins up the implementation class at runtime and links the call site. That's why lambdas don't generate a `.class` file per lambda and are cheaper than anonymous classes.

**Key difference from anonymous classes:** in a lambda, `this` refers to the **enclosing instance**. In an anonymous inner class, `this` refers to the anonymous instance itself. `[INFERRED]` — good follow-up.

**Effectively final:** a lambda can only capture local variables that are never reassigned. Reason: locals live on the stack and disappear when the method returns, so they must be *copied* into the lambda — allowing reassignment would create two divergent values.

### The four core functional interfaces — 🔴 `[REAL]` R5

| Interface | Method | Shape | Typical use |
|---|---|---|---|
| `Predicate<T>` | `boolean test(T)` | T → boolean | `filter(e -> e.getAge() > 30)` |
| `Function<T,R>` | `R apply(T)` | T → R | `map(Employee::getName)` |
| `Consumer<T>` | `void accept(T)` | T → void | `forEach(System.out::println)` |
| `Supplier<T>` | `T get()` | () → T | `orElseGet(() -> defaultValue())` |

Also worth naming: `BiFunction<T,U,R>`, `UnaryOperator<T>` (a `Function<T,T>`), `BinaryOperator<T>` (used by `reduce`), `BiPredicate`, `BiConsumer`, and the primitive specialisations `IntPredicate`/`ToIntFunction`/`IntUnaryOperator` that exist purely to avoid boxing.

**Composition — a strong bonus point:**
```java
Predicate<Employee> active = Employee::isActive;
Predicate<Employee> senior = e -> e.getSalary() > 100_000;
list.stream().filter(active.and(senior.negate())).toList();

Function<Integer,Integer> doubler = x -> x * 2;
Function<Integer,Integer> plusTen = x -> x + 10;
doubler.andThen(plusTen).apply(5);   // 20  → double first
doubler.compose(plusTen).apply(5);   // 30  → plusTen first
```

**`@FunctionalInterface`** is optional but you should say you use it: it makes the compiler enforce the single-abstract-method rule, so nobody accidentally adds a second method and breaks every lambda.

### Method references — 🟠 `[REAL]` R1, R11
Four kinds — being able to name all four is the whole question:

| Kind | Syntax | Equivalent lambda |
|---|---|---|
| Static | `Integer::parseInt` | `s -> Integer.parseInt(s)` |
| Instance of a **particular** object | `System.out::println` | `x -> System.out.println(x)` |
| Instance of an **arbitrary** object of a type | `String::toUpperCase` | `s -> s.toUpperCase()` |
| Constructor | `ArrayList::new` | `() -> new ArrayList<>()` |

The third one is where people stumble — `String::length` works as a `Function<String,Integer>` because the receiver *is* the argument.

### `default` and `static` interface methods — 🟠 `[REAL]` R1, R7
> "Java 8 added `default` methods so interfaces could evolve without breaking implementers. That's exactly why they exist: `Collection.stream()` had to be added to an interface that thousands of classes already implemented. `static` interface methods are utility methods that belong with the interface — like `Comparator.comparing()` — instead of a separate `XyzUtils` class. Java 9 added `private` interface methods so `default` methods can share code without exposing it."

`[INFERRED]` *"Does this make Java multiple-inheritance?"* → Multiple inheritance of **behaviour**, yes. Not of **state** — interfaces still can't have instance fields, which is what made C++-style multiple inheritance dangerous. And the compiler forces you to resolve conflicting defaults explicitly.

---

## Part 2 — Stream API

### Interview Answer — what is a Stream? 🔴
> "A stream is a pipeline for processing a sequence of elements. It's not a data structure — it doesn't store anything and doesn't modify the source. It's built from a source, then any number of **intermediate** operations that are lazy and return a new stream, ending in one **terminal** operation that triggers execution. Streams are single-use: consume one twice and you get `IllegalStateException`."

### Intermediate vs terminal — 🔴 `[REAL]` R1 asked this verbatim

| Intermediate (lazy, returns Stream) | Terminal (eager, triggers the pipeline) |
|---|---|
| `filter`, `map`, `flatMap`, `mapToInt` | `collect`, `forEach`, `reduce` |
| `distinct`, `sorted`, `peek` | `count`, `sum`, `min`, `max`, `average` |
| `limit`, `skip`, `takeWhile`, `dropWhile` (9+) | `anyMatch`, `allMatch`, `noneMatch` |
| `boxed`, `mapMulti` (16+) | `findFirst`, `findAny`, `toList` (16+), `toArray` |

**Laziness — prove you understand it:**
```java
List.of("a","bb","ccc").stream()
    .filter(s -> { System.out.println("filter " + s); return s.length() > 1; })
    .map(s -> { System.out.println("map " + s); return s.toUpperCase(); })
    .findFirst();
// Output:
// filter a
// filter bb
// map bb
```
It processes **element by element** through the whole pipeline (not stage by stage over the whole collection), and **short-circuits** at `findFirst`. `"ccc"` is never touched. Without a terminal operation, *nothing prints at all*. This one snippet answers "explain laziness" better than a paragraph.

**Stateless vs stateful intermediate ops** `[INFERRED]`: `filter`/`map` are stateless. `sorted`/`distinct` are **stateful** — they must buffer the whole stream before emitting, which kills short-circuiting and hurts parallel performance. Good depth signal.

### `map` vs `flatMap` — 🔴 `[REAL]` R7 asked verbatim
> "`map` is a 1-to-1 transform: N elements in, N elements out. `flatMap` is 1-to-many followed by flattening: each element becomes a stream, and those streams are concatenated into one. I use `flatMap` whenever mapping would give me a `Stream<List<X>>` and I actually want a `Stream<X>`."

```java
List<Order> orders = ...;   // each Order has List<Item> items

// map  → Stream<List<Item>>  → you'd need nested loops afterwards
List<List<Item>> nested = orders.stream().map(Order::getItems).toList();

// flatMap → Stream<Item>  → what you actually want
List<Item> all = orders.stream().flatMap(o -> o.getItems().stream()).toList();

BigDecimal revenue = orders.stream()
        .flatMap(o -> o.getItems().stream())
        .map(Item::getPrice)
        .reduce(BigDecimal.ZERO, BigDecimal::add);
```
`[INFERRED]` follow-up: *"`flatMap` on `Optional`?"* → `Optional.flatMap` unwraps a nested `Optional<Optional<T>>` that `map` would produce. Same concept, different container.

---

## Part 3 — Stream coding questions in the required format

Every question below uses: **Problem → Logic → Stream solution → Traditional solution → Complexity → Follow-up.**

Setup used throughout:
```java
record Employee(int id, String name, String dept, double salary, int age, String gender) {}
```

---

### Q1 — Character frequency in a string — 🔴 `[REAL]` R4 (Kiya.ai, asked verbatim: *"find character frequency using Java 8"*)

**Problem:** Given `"interview"`, produce each character's occurrence count.

**Logic:** Turn the string into a stream of characters, group identical characters together, and count each group. `groupingBy` with the `counting()` downstream collector does both steps in one pass.

**Stream solution:**
```java
Map<Character, Long> freq = "interview".chars()          // IntStream of code points
        .mapToObj(c -> (char) c)                          // → Stream<Character>
        .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
// {r=1, t=1, e=2, v=1, w=1, i=2, n=1}

// Preserve insertion order — a very common follow-up:
Map<Character, Long> ordered = "interview".chars().mapToObj(c -> (char) c)
        .collect(Collectors.groupingBy(Function.identity(),
                 LinkedHashMap::new, Collectors.counting()));
```

**Traditional solution:**
```java
Map<Character, Integer> freq = new HashMap<>();
for (char c : "interview".toCharArray()) {
    freq.put(c, freq.getOrDefault(c, 0) + 1);   // or freq.merge(c, 1, Integer::sum)
}
```

**Complexity:** Time O(n), Space O(k) where k = distinct characters (≤ 128 for ASCII, so effectively O(1)).

**Follow-ups:**
- `[INFERRED]` *First **non-repeating** character?* → build the ordered frequency map above, then `.entrySet().stream().filter(e -> e.getValue() == 1).map(Map.Entry::getKey).findFirst()`. **`LinkedHashMap` is mandatory here** — with a plain `HashMap` you'd return an arbitrary one. This is the trap.
- `[REAL]` R12 (EPAM): *First **repeating** character?* → same map, filter `> 1`, `findFirst`. Or single-pass with a `HashSet`: return the first char where `!set.add(c)`.
- `[INFERRED]` *Which is faster?* → The loop, meaningfully — no boxing of every char into `Character`, no collector machinery. Say this. Interviewers respect a candidate who knows streams cost something.

---

### Q2 — Filter + transform a list of objects — 🔴 `[REAL]` R2 (Cognizant, Feb 2025: *"filter students with roll number > 50 and concatenate first and last names"*)

**Problem:** From a list of students, keep those with `rollNo > 50` and return `"first last"` for each.

**Logic:** `filter` narrows, `map` transforms, `collect`/`toList` materialises. This is the archetypal stream question — if you can write this fluently you pass most stream rounds.

**Stream solution:**
```java
List<String> names = students.stream()
        .filter(s -> s.getRollNo() > 50)
        .map(s -> s.getFirstName() + " " + s.getLastName())
        .toList();                                  // Java 16+; else .collect(Collectors.toList())

// If they want a single string:
String joined = students.stream()
        .filter(s -> s.getRollNo() > 50)
        .map(s -> s.getFirstName() + " " + s.getLastName())
        .collect(Collectors.joining(", ", "[", "]"));
```

**Traditional solution:**
```java
List<String> names = new ArrayList<>();
for (Student s : students) {
    if (s.getRollNo() > 50) names.add(s.getFirstName() + " " + s.getLastName());
}
```

**Complexity:** O(n) time, O(n) space (output).

**Follow-ups:**
- `[INFERRED]` *Difference between `.toList()` and `.collect(Collectors.toList())`?* → `.toList()` (Java 16+) returns an **unmodifiable** list; `Collectors.toList()` returns a mutable `ArrayList` by contract-of-practice. `Collectors.toUnmodifiableList()` is the explicit older form.
- `[INFERRED]` *What if the list is null vs empty?* → A stream over an empty list is fine and yields an empty result; a null list NPEs on `.stream()`. Guard at the boundary.
- `[INFERRED]` *Order of `filter` and `map` — does it matter?* → Functionally no here, but **filter first** so `map` runs on fewer elements. If `map` is expensive that's a real win.

---

### Q3 — Group employees by department — 🔴 `[COMMON]` (top pattern across 2026 sources; the shape of R2)

**Problem:** Group employees by department; then count per department; then average salary per department.

**Logic:** `groupingBy` produces `Map<K, List<T>>`. The second argument — the **downstream collector** — replaces the `List` with whatever you want. This "classifier + downstream" idea is the single most valuable stream concept for interviews.

**Stream solutions:**
```java
// 1. Group
Map<String, List<Employee>> byDept =
    emps.stream().collect(Collectors.groupingBy(Employee::dept));

// 2. Count per department
Map<String, Long> countByDept =
    emps.stream().collect(Collectors.groupingBy(Employee::dept, Collectors.counting()));

// 3. Average salary per department
Map<String, Double> avgByDept =
    emps.stream().collect(Collectors.groupingBy(Employee::dept,
                          Collectors.averagingDouble(Employee::salary)));

// 4. Just the names, grouped
Map<String, List<String>> namesByDept =
    emps.stream().collect(Collectors.groupingBy(Employee::dept,
                          Collectors.mapping(Employee::name, Collectors.toList())));

// 5. Highest-paid employee per department  ← the most-asked variant
Map<String, Optional<Employee>> topByDept =
    emps.stream().collect(Collectors.groupingBy(Employee::dept,
                          Collectors.maxBy(Comparator.comparingDouble(Employee::salary))));

// 5b. Same, unwrapped — this is the version that impresses
Map<String, Employee> topByDeptClean =
    emps.stream().collect(Collectors.groupingBy(Employee::dept,
                          Collectors.collectingAndThen(
                              Collectors.maxBy(Comparator.comparingDouble(Employee::salary)),
                              Optional::get)));

// 6. Full stats in one pass
Map<String, DoubleSummaryStatistics> statsByDept =
    emps.stream().collect(Collectors.groupingBy(Employee::dept,
                          Collectors.summarizingDouble(Employee::salary)));
// statsByDept.get("IT").getMax() / .getAverage() / .getCount()

// 7. Two-level grouping
Map<String, Map<String, List<Employee>>> byDeptThenGender =
    emps.stream().collect(Collectors.groupingBy(Employee::dept,
                          Collectors.groupingBy(Employee::gender)));

// 8. Department with the most employees
String biggest = emps.stream()
    .collect(Collectors.groupingBy(Employee::dept, Collectors.counting()))
    .entrySet().stream()
    .max(Map.Entry.comparingByValue())
    .map(Map.Entry::getKey).orElse(null);
```

**Traditional solution (for #2):**
```java
Map<String, Integer> countByDept = new HashMap<>();
for (Employee e : emps) countByDept.merge(e.dept(), 1, Integer::sum);
```

**Complexity:** O(n) for all single-level groupings. #8 adds O(d log d)-ish for the max over d departments — really O(d).

**Follow-ups:**
- `[INFERRED]` *`groupingBy` vs `toMap`?* → `toMap` assumes **unique** keys and throws `IllegalStateException` on a duplicate unless you supply a merge function: `Collectors.toMap(Employee::id, e -> e, (a,b) -> a)`. `groupingBy` expects collisions by design.
- `[INFERRED]` *`groupingBy` vs `partitioningBy`?* → `partitioningBy` takes a **Predicate** and always returns exactly two keys, `true` and `false` — **both present even if empty**. `groupingBy` takes a Function and returns only keys that occurred. Use partitioning for a boolean split: `partitioningBy(e -> e.salary() > 50_000)`.
- `[INFERRED]` *Second-highest salary per department in one pipeline?* → group with `mapping(Employee::salary, toList())`, then per entry `stream().distinct().sorted(reverseOrder()).skip(1).findFirst()`. Say out loud that a `TreeSet` or SQL window function is cleaner — knowing when *not* to use streams is a plus.
- `[INFERRED]` *What map type does `groupingBy` return?* → `HashMap` by default; use the 3-arg form with `TreeMap::new` for sorted keys or `LinkedHashMap::new` for insertion order.

---

### Q4 — `reduce` — 🟠 `[COMMON]`

**Problem:** Total salary; longest name; multiply all elements.

**Logic:** `reduce` folds a stream into one value using an associative accumulator. Three overloads — know all three.

```java
// 1-arg → Optional<T> (empty stream has no answer)
Optional<Double> total = emps.stream().map(Employee::salary).reduce(Double::sum);

// 2-arg → identity + accumulator → always returns a value
double total2 = emps.stream().map(Employee::salary).reduce(0.0, Double::sum);

// 3-arg → identity, accumulator, COMBINER (only used in parallel)
int totalChars = names.stream().reduce(0, (acc, s) -> acc + s.length(), Integer::sum);

String longest = names.stream().reduce((a, b) -> a.length() >= b.length() ? a : b).orElse("");
```
**Traditional:** a `for` loop with an accumulator variable.
**Complexity:** O(n).

**Follow-ups:**
- `[INFERRED]` *Why must the accumulator be associative?* → Because in parallel the stream is split, reduced independently, then combined. Non-associative operations give different answers depending on the split. Subtraction is the counterexample.
- `[INFERRED]` *`reduce` vs `collect`?* → `reduce` is for **immutable** folding (numbers, strings). `collect` is a *mutable* reduction into a container and is far more efficient for building collections — `reduce` with string concatenation is O(n²).
- `[INFERRED]` *What's the identity for `sum`? For `multiply`?* → 0 and 1. It must satisfy `f(identity, x) == x`, or parallel results break.

---

### Q5 — Find duplicates in a list — 🔴 `[REAL]` R14 (Feb 2026 test) / R3 (variant)

**Problem:** Return elements appearing more than once.

**Logic:** Two idiomatic ways — frequency map, or a "seen" set where `add` returning false means duplicate.

```java
// Stream, frequency-map style
List<String> dupes = list.stream()
    .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()))
    .entrySet().stream().filter(e -> e.getValue() > 1)
    .map(Map.Entry::getKey).toList();

// Stream, seen-set style — single pass, O(n), and shorter
Set<String> seen = new HashSet<>();
List<String> dupes2 = list.stream().filter(s -> !seen.add(s)).distinct().toList();
```
```java
// Traditional
Set<String> seen = new HashSet<>(), dupes = new HashSet<>();
for (String s : list) if (!seen.add(s)) dupes.add(s);
```
**Complexity:** O(n) time, O(n) space.

**Follow-ups:**
- `[INFERRED]` *The seen-set version uses a side effect inside `filter` — is that OK?* → It works but violates the stateless-lambda contract and **breaks in parallel**. Mention that. This is exactly the kind of nuance that separates candidates.
- `[INFERRED]` *Find the first duplicate?* → `.filter(s -> !seen.add(s)).findFirst()`.
- `[REAL]` R3 (Capgemini): *Remove duplicates from a **sorted array in-place**, return the new length* → that's a two-pointer problem, not a stream one. See file 09.

---

### Q6 — Sorting with streams — 🔴 `[COMMON]`

```java
// By salary descending, then name ascending
List<Employee> sorted = emps.stream()
    .sorted(Comparator.comparingDouble(Employee::salary).reversed()
            .thenComparing(Employee::name))
    .toList();

// Top 3 earners
List<Employee> top3 = emps.stream()
    .sorted(Comparator.comparingDouble(Employee::salary).reversed())
    .limit(3).toList();

// Nth highest DISTINCT salary
Optional<Double> secondHighest = emps.stream()
    .map(Employee::salary).distinct()
    .sorted(Comparator.reverseOrder())
    .skip(1).findFirst();
```
**Complexity:** O(n log n) — `sorted` is a stateful op that buffers everything.
`[INFERRED]` *Top 3 without sorting everything?* → A bounded min-heap (`PriorityQueue` of size 3) is O(n log k). Worth naming for large n.

---

### Q7 — `Optional` — 🟠 `[REAL]` R11

> "`Optional` is a container that may or may not hold a value. Its purpose is to make absence **explicit in the return type**, so callers can't forget to handle it. It's designed as a **return type** — not for fields, not for parameters, and it isn't serializable."

```java
// Good
return repo.findById(id)
           .map(this::toDto)
           .orElseThrow(() -> new ResourceNotFoundException("User", id));

String name = Optional.ofNullable(user.getName()).filter(s -> !s.isBlank()).orElse("Unknown");

// Bad — defeats the entire purpose
if (opt.isPresent()) { return opt.get(); } else { return null; }
```

| Method | Behaviour |
|---|---|
| `of(v)` | NPEs if v is null |
| `ofNullable(v)` | Empty if v is null — **the one you usually want** |
| `orElse(x)` | x is **always evaluated**, even when a value is present |
| `orElseGet(sup)` | Supplier runs **only** when empty — use this if the default is expensive |
| `orElseThrow(sup)` | Throws when empty |
| `map` / `flatMap` / `filter` | Chain without null checks |
| `ifPresent` / `ifPresentOrElse` (9+) | Side-effecting consumption |

`[INFERRED]` *`orElse` vs `orElseGet` — the classic trap:*
```java
Optional.of("cached").orElse(expensiveDbCall());     // expensiveDbCall() RUNS anyway
Optional.of("cached").orElseGet(() -> expensiveDbCall());  // does NOT run
```
`[INFERRED]` *Why not use `Optional` as a field?* → Not `Serializable`, adds an allocation per field, and JPA/Jackson don't handle it cleanly. Use it at API boundaries.

---

### `parallelStream` — 🟡 know the trap, don't advocate
> "`parallelStream()` splits the work across the common ForkJoinPool. I'm cautious with it: it only pays off with a large dataset, a genuinely CPU-bound operation, and a cheaply-splittable source like an `ArrayList`. It's actively harmful for I/O — a blocking DB or HTTP call inside a parallel stream ties up the **shared common pool** that the whole JVM uses. And any shared mutable state in the lambda becomes a race condition."

Saying this correctly is worth more than any parallel-stream trick.

---

## Part 4 — Java 17 / Modern Java: Must Know / Good to Know / Can Skip

You asked me to be decisive rather than dump every feature. Here's the call, grounded in the evidence: Java 17 was asked in R13 (Cyient, Oct 2025) — but at **5–8 YOE**. In my 1–2 YOE reports it did **not** appear. So the realistic posture is: *don't be caught out, don't over-invest.*

### 🔴 MUST KNOW (a 30-second answer each — these are cheap and they signal currency)

**1. Records** — the highest-value modern feature for you.
```java
public record OrderDto(Long id, String customer, BigDecimal amount) {}
```
> "A record is a transparent carrier for immutable data. The compiler generates the canonical constructor, accessors (`id()`, not `getId()`), `equals`, `hashCode`, and `toString` from the components. Records are implicitly `final` and can't extend a class. I use them for DTOs and API response objects, where they replace ~40 lines of Lombok or boilerplate."

Validation goes in a **compact constructor**:
```java
public record OrderDto(Long id, String customer, BigDecimal amount) {
    public OrderDto {                                    // no parameter list
        if (amount.signum() < 0) throw new IllegalArgumentException("amount must be >= 0");
        customer = customer.trim();                      // normalise before assignment
    }
}
```
`[INFERRED]` *Can a record be a JPA entity?* → **No, and say so confidently**: JPA requires a no-arg constructor and mutable fields for proxying and dirty checking. Records are perfect for DTOs and **projections**, not entities. This is a great answer because it shows you've actually hit the boundary.

**2. `var` (Java 10)** — local type inference. Still statically typed; the compiler infers the type. Locals only — not fields, not parameters, not return types.

**3. Text blocks (Java 15)** — 10 seconds to learn, occasionally asked.
```java
String query = """
        SELECT e.name, d.name
        FROM employee e JOIN department d ON e.dept_id = d.id
        WHERE e.salary > ?
        """;
```

**4. Pattern matching for `instanceof` (Java 16)** — you'll use it naturally in `equals()`.
```java
if (o instanceof Employee e && e.salary() > 100_000) { ... }   // no cast needed
```

**5. Switch expressions (Java 14)** — arrow form, returns a value, no fall-through, exhaustive.
```java
String category = switch (status) {
    case NEW, PENDING -> "open";
    case SHIPPED      -> "in-transit";
    case DELIVERED    -> "closed";
    // no default needed for an exhaustive enum switch
};
```

### 🟠 GOOD TO KNOW (2 sentences each, don't go deeper)

**Sealed classes (Java 17)** — `[REAL]` R13
> "A sealed class restricts which classes may extend it via a `permits` clause. Two payoffs: it models a genuinely closed domain — like a `PaymentMethod` hierarchy nothing external should extend — and it lets the compiler verify a `switch` over the hierarchy is exhaustive, so no `default` branch is needed and adding a new subtype becomes a compile error everywhere it must be handled."
```java
public sealed interface PaymentMethod permits Card, Upi, Wallet {}
```

**Virtual threads (Java 21)** — the correct posture at your level:
> "Virtual threads are lightweight threads scheduled by the JVM instead of the OS, so you can have millions of them. They target the classic thread-per-request server: a blocking call now parks a cheap virtual thread and *unmounts* it from its carrier OS thread instead of blocking a scarce platform thread. That gives you reactive-level scalability with plain blocking code. I haven't run them in production, but the main caveats I know are pinning inside `synchronized` blocks and native calls, and that pooling them is an anti-pattern — you create one per task."
Saying *"I haven't used them in production but here's the model"* is the recommended answer per 2026 recruiter sources. Nobody expects production experience.

**Enhanced NPE messages (Java 14)**, **`Stream.toList()` (16)**, **`String.formatted()`/`isBlank()`/`strip()`/`repeat()` (11)** — one line each.

### 🟢 CAN SKIP (know the name only)
Pattern matching for `switch` deconstruction · Module system (JPMS) · Foreign Function & Memory API · Structured concurrency · Scoped values · Vector API · GraalVM native image internals · Record patterns.

### The version question you should be ready for
`[INFERRED]` *"Which Java version have you worked on, and what would you recommend for a new project?"*
> "We're on Java 17 with Spring Boot 3, which was the practical baseline since Boot 3 requires 17. For a greenfield service today I'd go Java 21 — it's the current LTS, and virtual threads matter for a request-per-thread backend. The migration cost from 17 to 21 is low; the big jump was 8 → 17 because of `javax` → `jakarta` and the removal of internal APIs."

That answer is short, opinionated, current, and shows you know the *migration* pain, which is what the question is really probing.
