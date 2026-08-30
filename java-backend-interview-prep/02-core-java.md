# 02 — Core Java

Priority map first, then the answers. Items are ordered by interview ROI, **not** by textbook order.

---

## Priority map for this file

| Topic | Priority | Why |
|---|---|---|
| Interface vs abstract class | 🔴 | Most-repeated question in my entire research sample (R5, R7, R9×2, R11) |
| HashMap internals | 🔴 | The universal depth-probe. Five follow-ups deep |
| `equals()` / `hashCode()` contract | 🔴 | Always follows HashMap. Also a favourite output question |
| String / StringBuilder / StringBuffer + String pool | 🔴 | R6, R7. Cheap and always asked |
| Overloading vs overriding | 🔴 | R5, R9 |
| Exception handling, checked vs unchecked | 🔴 | R4, R7 |
| Collections: ArrayList vs LinkedList, Set/Map families | 🔴 | Framework-level, always asked |
| Immutability + how to build an immutable class | 🟠 | R1-adjacent; common LinkedIn checklist item |
| `static` and `final` | 🟠 | R5, R7 |
| JVM memory + GC | 🟠 | R1, R7, R9. R7 was asked *which algorithm* |
| Comparable vs Comparator | 🟠 | Standard |
| ConcurrentHashMap | 🟠 | Follow-up to HashMap, not standalone |
| Generics | 🟡 | Usage-level only. Type erasure is a bonus |
| Wrapper classes / autoboxing | 🟡 | Mostly an output-question topic (Integer cache) |
| `Object` class methods, cloning deep vs shallow | 🟡 | Occasional |
| Inner/anonymous classes, enums | 🟡 | Rare standalone |
| Reflection, annotations processing, ClassLoader depth | 🟢 | Trivia at your level. Know the *word* ClassLoader |
| Serialization internals, `transient`, `Externalizable` | 🟢 | Rarely asked below senior |

---

## 1. Interface vs Abstract Class — 🔴 `[REAL]` R5, R7, R9, R11

### Interview Answer (say this in ~45 seconds)
> "An abstract class is for an **is-a** relationship where subclasses share state and partial implementation — it can have fields, constructors, and any access modifier. An interface is for a **capability contract** — what a type can do, with no instance state. The practical rule I use: if I need shared mutable state or a constructor, abstract class; if I need multiple types across unrelated hierarchies to expose the same behaviour, interface. Since Java 8 interfaces can have `default` and `static` methods, and since Java 9 `private` methods too, so the *code-sharing* argument for abstract classes got much weaker — but a class can still only extend one abstract class while implementing many interfaces."

### Deep Explanation

| | Abstract class | Interface |
|---|---|---|
| State | Instance fields, any modifier | Only `public static final` constants |
| Constructor | Yes (runs via `super()`) | No |
| Methods | Abstract + concrete, any access modifier | `public abstract` by default; `default`, `static` (Java 8), `private` (Java 9) |
| Inheritance | Single | Multiple |
| Purpose | Share implementation up a hierarchy | Define a contract across hierarchies |

### Internal Logic
An abstract class participates in the normal class-initialization chain: its constructor runs, its fields are allocated in the object's heap layout. An interface has no instance representation at all — it contributes only to the type hierarchy and to `invokeinterface` dispatch. That's *why* multiple inheritance is safe for interfaces (no state to conflict) and unsafe for classes.

**The diamond problem for `default` methods:** if two interfaces provide the same `default` method, the compiler forces you to resolve it explicitly:
```java
interface A { default String hi() { return "A"; } }
interface B { default String hi() { return "B"; } }
class C implements A, B {
    @Override public String hi() { return A.super.hi(); }  // must disambiguate
}
```

### Real Project Example
> "In our order service, `PaymentProcessor` was an interface — `CardProcessor`, `UpiProcessor`, `WalletProcessor` implement it and Spring injects the right one by qualifier. But all three extended `AbstractPaymentProcessor`, an abstract class holding the shared audit-logging and idempotency-key check in a `template` method, with a single abstract `doCharge()` that each subclass implements. Interface for the contract Spring wires against, abstract class for the shared plumbing."

That answer is worth 3× a textbook answer because it shows both used *together*, correctly.

### Common Mistake
Saying *"interfaces can't have method bodies"* — wrong since Java 8, and interviewers specifically probe this (R9 asked for "Java 8 distinctions"). Also: saying you'd use an abstract class "for reusability" without mentioning that a class can only extend one.

### Follow-ups
- `[REAL]` R9: *"Can an abstract class always substitute an interface?"* → No: it burns your single inheritance slot, can't be implemented by a class already extending something else, and forces subclasses to inherit state they may not want.
- `[REAL]` R9: *"When would you use which?"* → answer above.
- `[INFERRED]` Can an abstract class have no abstract methods? → Yes; it just becomes non-instantiable. Legitimate for a base class you never want instantiated directly.
- `[INFERRED]` Can an interface have a `main` method? → Yes, since Java 8 (`static` methods are allowed).
- `[INFERRED]` Why did Java 8 add `default` methods? → Backward compatibility: to add `stream()` to `Collection` without breaking every existing implementation.

**Difficulty:** Easy to ask, Medium to answer well.

---

## 2. HashMap — internal working — 🔴 `[REAL]` R1, R7, R9, R11

This is *the* question. Interviewers use it as a ladder. Know all five rungs.

### Interview Answer
> "A HashMap is an array of buckets — `Node[] table`, default capacity 16. On `put`, it takes the key's `hashCode()`, spreads it with `h ^ (h >>> 16)` to mix high bits into the low bits, then indexes with `hash & (n-1)`. If the bucket is empty it stores a Node. If not, it's a collision: it walks the chain comparing `hash` first, then `equals()`. Equal key → value replaced; otherwise appended. When the number of entries exceeds capacity × load factor (0.75), it resizes to double capacity and rehashes. Since Java 8, if a single bucket's chain exceeds 8 nodes *and* the table is at least 64, that bucket converts to a red-black tree so worst-case lookup goes from O(n) to O(log n)."

### Internal Logic — the details that win the follow-ups

**Why `h ^ (h >>> 16)`?** Because the index is `hash & (n-1)`, and with n=16 only the low 4 bits matter. Two keys differing only in high bits would collide constantly. XORing the high 16 bits down mixes that entropy into the range that's actually used. Cheap (one shift, one XOR) and effective.

**Why is capacity always a power of 2?** So `hash & (n-1)` can replace `hash % n`. Bitwise AND is far cheaper than modulo, and with a power-of-2 size it's exactly equivalent for non-negative values.

**Resize:** creates a table of 2n and redistributes. Java 8 optimisation: because capacity doubles, an entry either stays at index `i` or moves to `i + oldCapacity` — determined by a single bit test (`hash & oldCap`), so it splits each bucket's list into a "lo" and "hi" list without recomputing indices.

**Treeify thresholds:** `TREEIFY_THRESHOLD = 8`, `MIN_TREEIFY_CAPACITY = 64`, `UNTREEIFY_THRESHOLD = 6`. Below 64 capacity it resizes instead of treeifying. The 6/8 gap prevents thrashing between the two forms.

**Null:** exactly one `null` key is allowed, always stored in bucket 0 (its hash is defined as 0). Multiple null values are fine.

### Code — the collision demo interviewers love
```java
class BadKey {
    private final String v;
    BadKey(String v) { this.v = v; }
    @Override public int hashCode() { return 1; }              // every key collides
    @Override public boolean equals(Object o) {
        return o instanceof BadKey b && b.v.equals(this.v);
    }
}
// All entries land in bucket 0 → O(n) chain → treeified past 8 entries.
// A HashMap with a constant hashCode is a linked list wearing a costume.
```

### Real Project Example
> "We had a `Map<CustomerKey, Quote>` cache where `CustomerKey` overrode `equals` but not `hashCode`. Lookups silently missed — every `get` returned null even though the key was 'in' the map — because different hashes sent the lookup to a different bucket entirely. Fixed by generating both from the same fields and making the key immutable."

### Common Mistake
- Saying it "uses `equals` to find the bucket". It uses **hash** to find the bucket, then `equals` **within** the bucket.
- Saying Java 8 replaced linked lists with trees. It replaced them *conditionally* — only past 8 nodes with capacity ≥ 64.
- Forgetting the initial-capacity point: `new HashMap<>(1000)` doesn't hold 1000 before resizing — it resizes at 1000 × 0.75.

### Follow-up tree (the real conversation)
```
What is a HashMap?
 └─> How does it work internally?                          [REAL] R11 asked "internal implementation"
      └─> What happens on a hash collision?
           └─> What changed in Java 8?  (treeification)
                └─> Why 8? Why does capacity 64 matter?
      └─> What happens during resizing?
           └─> Why is capacity a power of two?
      └─> Why are equals() and hashCode() important here?
           └─> What breaks if a key is mutated after insertion?
      └─> HashMap vs Hashtable?                            [REAL] R1, R9
           └─> HashMap vs ConcurrentHashMap?
                └─> How does CHM achieve thread-safety without locking the whole map?
```

### HashMap vs Hashtable vs ConcurrentHashMap — 🔴 `[REAL]` R1, R9

| | HashMap | Hashtable | ConcurrentHashMap |
|---|---|---|---|
| Thread-safe | No | Yes — every method `synchronized` | Yes — fine-grained |
| Locking | — | Whole object (one lock) | Java 8+: CAS for empty bins, `synchronized` on the **bin head node** for occupied ones |
| null key/value | 1 null key, many null values | Neither | Neither |
| Iterator | Fail-fast (`ConcurrentModificationException`) | Fail-fast (Enumeration is not) | Weakly consistent — never throws CME, may reflect concurrent updates |
| Status | Standard | Legacy since Java 1.2 | The correct concurrent choice |

**Why CHM disallows nulls:** with `map.get(k) == null` you couldn't distinguish "absent" from "present with null value", and in a concurrent map you can't re-check with `containsKey` atomically. Doug Lea removed the ambiguity by disallowing null.

**Why not `Collections.synchronizedMap()`?** It's Hashtable-grade — one lock for the whole map. CHM locks per bucket, so N threads hitting N different buckets don't contend at all.

---

## 3. equals() and hashCode() — 🔴 `[REAL]` (LinkedIn checklist R1 source, implied R9)

### Interview Answer
> "The contract is: if two objects are `equals`, they **must** have the same `hashCode`. The reverse isn't required — unequal objects may share a hash, that's just a collision. Every hash-based collection depends on this: `HashMap` uses `hashCode` to pick the bucket and `equals` to find the entry inside it. So if you override one without the other, your objects break inside `HashMap`, `HashSet`, and `distinct()` in streams."

### Internal Logic
`Object.equals` is reference equality (`==`). `Object.hashCode` is an identity hash derived from the object — historically related to the memory address, in modern JVMs typically a per-object value stored in the mark word of the object header and generated lazily on first use.

**The mutable-key trap:**
```java
Set<Employee> set = new HashSet<>();
Employee e = new Employee(1, "Ravi");
set.add(e);
e.setName("Rahul");            // hashCode changes
System.out.println(set.contains(e)); // false — object is in the map, but in the WRONG bucket
```
This is a favourite. The object is unreachable in a set that contains it — a real memory leak pattern.

### Code — correct implementation
```java
public final class Employee {
    private final Long id;
    private final String email;

    @Override public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Employee other)) return false;   // pattern matching, Java 16+
        return Objects.equals(id, other.id) && Objects.equals(email, other.email);
    }

    @Override public int hashCode() {
        return Objects.hash(id, email);   // MUST use the same fields as equals
    }
}
```

### Common Mistake
Using `getClass() != o.getClass()` vs `instanceof` without being able to justify it. Short answer: `getClass()` is stricter and keeps the contract symmetric under inheritance; `instanceof` allows subclass equality but can break symmetry. For JPA entities with proxies, `instanceof` is generally the safer choice.

### Follow-ups
- `[INFERRED]` Can two unequal objects have the same hashCode? → Yes, that's a collision. Legal.
- `[INFERRED]` Can two equal objects have different hashCodes? → No, that violates the contract and breaks hash collections.
- `[INFERRED]` What if `hashCode()` always returns a constant? → Legal but pathological: every entry in one bucket, O(n) lookups.
- `[INFERRED]` How does a record handle this? → `record` auto-generates `equals`, `hashCode`, `toString` from all components. Best 1-line answer for a value object.

---

## 4. String, StringBuilder, StringBuffer & the String Pool — 🔴 `[REAL]` R6, R7

### Interview Answer
> "`String` is immutable — every 'modification' creates a new object, which is why string concatenation in a loop is O(n²). `StringBuilder` is a mutable char buffer, not thread-safe, and is what you use 99% of the time. `StringBuffer` is the same API but with every method `synchronized` — legacy, and you almost never need it because a builder is normally local to one method, so it's not shared across threads anyway."

### Internal Logic

**Why is String immutable?**
1. **String pool safety** — literals are shared; if one reference could mutate the value, every other reference would see it change.
2. **Security** — file paths, URLs, and credentials passed to APIs can't be modified after a validation check (a classic TOCTOU defence).
3. **Thread safety** for free.
4. **Hash caching** — `String` caches its `hashCode` in a field, valid only because the value never changes. This is why `String` is the ideal `HashMap` key.

**The String pool:** a JVM-managed set of unique string literals. **Since Java 7 it lives in the heap** (moved out of PermGen), so it's garbage-collectable and sizeable.

```java
String a = "java";              // pool
String b = "java";              // same pooled object
String c = new String("java");  // NEW heap object, pool untouched
String d = c.intern();          // returns the pooled reference

a == b;   // true
a == c;   // false   ← the classic output question
a == d;   // true
a.equals(c); // true
```

**Compile-time vs runtime concatenation:**
```java
String s1 = "ja" + "va";        // folded by the compiler into the literal "java" → pooled
String part = "ja";
String s2 = part + "va";        // runtime concat → new object, NOT pooled
s1 == "java";   // true
s2 == "java";   // false
```

### Real Project Example
> "We built CSV export by concatenating strings in a loop over ~50,000 rows. It took ~40 seconds and hammered GC because each `+=` allocated a whole new char array. Switching to a single `StringBuilder` with a pre-sized capacity brought it to well under a second — same algorithm, the difference was purely allocation."

### Common Mistake
Saying "use StringBuffer when you need thread safety" as if that's common advice. Push back on yourself: a `StringBuilder` local to a method is already thread-confined. Sharing a mutable buffer across threads is usually a design smell.

### Follow-ups
- `[REAL]` R6: *"String vs StringBuffer when there are many data updates?"* → StringBuffer/Builder; String creates a new object per update.
- `[REAL]` R7: *"Explain the String pool."*
- `[INFERRED]` Is `String` final? Why? → Yes — to preserve immutability. A mutable subclass could be passed anywhere a `String` is expected.
- `[INFERRED]` What does `intern()` do? → Returns the canonical pooled instance, adding it if absent.
- `[INFERRED]` How many objects does `new String("abc")` create? → Up to two: the pooled literal (if not already present) and the new heap object.

---

## 5. Overloading vs Overriding — 🔴 `[REAL]` R5, R9

### Interview Answer
> "Overloading is compile-time polymorphism — same method name, different parameter list, resolved by the compiler from the static types. Overriding is runtime polymorphism — a subclass replaces a superclass method with the same signature, and the JVM picks the implementation from the object's actual type at runtime via the virtual method table."

### Internal Logic — `[REAL]` R9 asked *"the JVM's role in dynamic polymorphism"*
Each class has a **vtable** (method table) built at class-load time. A call like `animal.speak()` compiles to `invokevirtual`, which resolves through the vtable of the object's *actual* runtime class — so the subclass override wins. Overloading, by contrast, is fully resolved by `javac`: it burns the exact method descriptor into the bytecode based on declared types. The JVM does nothing dynamic for it.

Rules for overriding: same signature, return type covariant (subtype allowed), access modifier not more restrictive, and checked exceptions cannot be broadened.

### Code — the trap
```java
class Parent { void show(Object o) { System.out.println("Parent-Object"); } }
class Child extends Parent {
    void show(Object o) { System.out.println("Child-Object"); }
    void show(String s) { System.out.println("Child-String"); }   // overload
}

Parent p = new Child();
p.show("hello");   // → "Child-Object"
```
**Why:** the compiler sees `p` as type `Parent`, and `Parent` only has `show(Object)` — so it binds to that signature. At runtime the *override* in `Child` is selected. Overload resolution is static; override selection is dynamic. This one question tests both concepts at once.

### Method hiding — `[REAL]` R1 (asked directly, Feb 2026)
```java
class Parent { static void greet() { System.out.println("Parent"); } }
class Child extends Parent { static void greet() { System.out.println("Child"); } }

Parent p = new Child();
p.greet();   // → "Parent"   ← NOT overriding. This is HIDING.
```
**Static methods are not polymorphic.** They bind to the *reference* type at compile time (`invokestatic`). Same applies to fields — fields are never overridden, only hidden. Say the word **"hiding"** explicitly; it's what the interviewer is listening for.

### Follow-ups
- `[REAL]` R9: *"Can we overload the `main` method?"* → Yes, freely. But the JVM only ever invokes `public static void main(String[])` as the entry point; the others are ordinary methods.
- `[INFERRED]` Can you override a `private` method? → No — it isn't inherited, so you're declaring a new method.
- `[INFERRED]` Can you override a `final` method? → No, that's the point of `final`.
- `[INFERRED]` Can you override a constructor? → No. Constructors are not inherited.
- `[INFERRED]` Can an overriding method throw a broader checked exception? → No. Narrower or none, or any unchecked exception.

---

## 6. Exception Handling — 🔴 `[REAL]` R4, R7

### Interview Answer
> "Everything descends from `Throwable`, which splits into `Error` — JVM-level problems you shouldn't catch, like `OutOfMemoryError` and `StackOverflowError` — and `Exception`. Under `Exception`, `RuntimeException` and its subclasses are *unchecked*: the compiler doesn't force you to handle them, and they represent programming bugs like `NullPointerException` or `IllegalArgumentException`. Everything else is *checked*: the compiler forces a `try/catch` or a `throws`, and they represent recoverable external conditions like `IOException` or `SQLException`. My rule in Spring services is to throw unchecked custom exceptions and translate them centrally in a `@ControllerAdvice` — checked exceptions leak infrastructure concerns into service signatures."

### Internal Logic
The compiler enforces checked exceptions via the method's `throws` clause; the JVM itself has no notion of checked vs unchecked. At runtime, a thrown exception unwinds the stack frame by frame looking for a matching handler in each frame's **exception table**; if none is found, the thread's `UncaughtExceptionHandler` runs and the thread dies.

**`finally` and the return trap:**
```java
static int f() {
    try { return 1; }
    finally { return 2; }   // swallows the try's return AND any exception
}
// → 2.  Never return from finally. Static analysers flag it for exactly this reason.
```

**try-with-resources — `[REAL]` R7 asked try-catch vs try-with-resources:**
```java
try (Connection conn = dataSource.getConnection();
     PreparedStatement ps = conn.prepareStatement(SQL)) {
    // ...
}   // closed in REVERSE order, automatically, even on exception
```
The advantage beyond brevity: with a manual `finally`, if the body throws *and* `close()` throws, the close exception replaces the original and you lose the real cause. Try-with-resources keeps the original and attaches the close failure as a **suppressed** exception (`getSuppressed()`).

### Code — custom exception `[REAL]` R4 asked exactly this
```java
public class ResourceNotFoundException extends RuntimeException {
    private final String resource;
    private final Object id;

    public ResourceNotFoundException(String resource, Object id) {
        super("%s not found with id: %s".formatted(resource, id));
        this.resource = resource;
        this.id = id;
    }
    public String getResource() { return resource; }
    public Object getId() { return id; }
}
```
Extend `RuntimeException` for business errors (no caller ceremony), `Exception` only when you genuinely want to force the caller to handle it. Always keep the cause: `super(message, cause)`.

### Common Mistake
- `catch (Exception e) { e.printStackTrace(); }` — swallows the error, writes to stdout, and continues with corrupted state. Say explicitly that you log with context and rethrow or translate.
- Catching `Throwable` — you'll catch `OutOfMemoryError` and pretend you recovered.
- Not knowing that `finally` runs even after `return`, but **not** after `System.exit()` or a JVM crash.

### Follow-ups
- `[REAL]` R4: *"How do you handle exceptions globally in Spring Boot?"* → `@RestControllerAdvice` + `@ExceptionHandler`. Full answer in file 06.
- `[INFERRED]` Can you catch multiple exceptions in one block? → `catch (IOException | SQLException e)` — Java 7+; `e` is implicitly final.
- `[INFERRED]` What's exception chaining? → Wrapping a low-level cause in a domain exception so the stack trace preserves both.
- `[INFERRED]` Difference between `throw` and `throws`? → `throw` raises an instance; `throws` declares what a method may propagate.
- `[INFERRED]` What happens if an exception is thrown inside a `catch` block? → It propagates; `finally` still runs first.

---

## 7. Collections framework — 🔴

### Interview Answer
> "Three main interfaces under `Collection`: `List` (ordered, duplicates), `Set` (no duplicates), `Queue` (FIFO-ish). `Map` is separate — it doesn't extend `Collection`. The implementation choice is basically about the backing data structure: array, linked nodes, hash table, or balanced tree."

### The comparison table you must be able to produce

| | Backing structure | get(i) | add (end) | add/remove (middle) | contains | Ordering |
|---|---|---|---|---|---|---|
| `ArrayList` | Resizable array | **O(1)** | Amortised O(1) | O(n) shift | O(n) | Insertion |
| `LinkedList` | Doubly-linked nodes | O(n) | O(1) | **O(1)** *if you hold the node* | O(n) | Insertion |
| `HashSet` | HashMap keys | — | O(1) | O(1) | **O(1)** | None |
| `LinkedHashSet` | Hash + linked list | — | O(1) | O(1) | O(1) | Insertion |
| `TreeSet` | Red-black tree | — | O(log n) | O(log n) | O(log n) | **Sorted** |
| `HashMap` | Bucket array | — | O(1) | O(1) | O(1) | None |
| `LinkedHashMap` | Hash + linked list | — | O(1) | O(1) | O(1) | Insertion **or access** |
| `TreeMap` | Red-black tree | — | O(log n) | O(log n) | O(log n) | **Sorted by key** |
| `ArrayDeque` | Circular array | — | O(1) both ends | — | O(n) | Insertion |
| `PriorityQueue` | Binary heap | peek O(1) | O(log n) | poll O(log n) | O(n) | **Heap order** |

### The point interviewers actually want on ArrayList vs LinkedList
> "In practice I default to `ArrayList` even for middle insertions, unless the list is large *and* I'm already positioned via an iterator. `LinkedList`'s O(1) insert is only true once you're at the node — reaching it is O(n). And `ArrayList` wins badly on cache locality because its elements are contiguous, while `LinkedList` chases pointers all over the heap and allocates a node object per element. `LinkedList`'s real use case is as a `Deque`, and even there `ArrayDeque` is faster."

That answer signals real experience. "LinkedList is better for insertions" signals a textbook.

### ArrayList growth internals
Default capacity 10 (lazily allocated on first add). On overflow: `newCapacity = oldCapacity + (oldCapacity >> 1)` → **1.5×**, then `Arrays.copyOf`. Contrast with `HashMap`'s 2× — different because HashMap needs power-of-two for the index mask.

### `LinkedHashMap` — the LRU cache trick 🟠
```java
// A 100-entry LRU cache in 5 lines — a genuinely good thing to know
Map<String, Data> lru = new LinkedHashMap<>(16, 0.75f, true) {  // true = ACCESS order
    @Override protected boolean removeEldestEntry(Map.Entry<String, Data> e) {
        return size() > 100;
    }
};
```
`[INFERRED]` follow-up: *"Implement an LRU cache"* — this is the answer if allowed to use the JDK; otherwise HashMap + doubly-linked list.

### Fail-fast vs fail-safe
`ArrayList`/`HashMap` iterators track a `modCount`; structural modification during iteration throws `ConcurrentModificationException` on the next `next()`. It's a **bug detector, not a guarantee**. `ConcurrentHashMap` and `CopyOnWriteArrayList` iterators are weakly consistent / snapshot-based and never throw.

```java
// Wrong — throws CME
for (String s : list) { if (s.isEmpty()) list.remove(s); }
// Right
list.removeIf(String::isEmpty);
// Also right
Iterator<String> it = list.iterator();
while (it.hasNext()) { if (it.next().isEmpty()) it.remove(); }
```

### Comparable vs Comparator — 🟠
> "`Comparable` is the type's **natural ordering** — implemented by the class itself, one ordering, `compareTo`. `Comparator` is an **external** ordering — a separate object, as many as you want, `compare`. If I own the class and there's one obvious order (like `id`), `Comparable`. If I'm sorting someone else's class, or need multiple orderings, `Comparator`."

```java
employees.sort(Comparator.comparing(Employee::getDept)
                         .thenComparing(Employee::getSalary, Comparator.reverseOrder())
                         .thenComparing(Employee::getName));
```
`[INFERRED]` follow-up: *"What happens if `compareTo` is inconsistent with `equals`?"* → `TreeSet`/`TreeMap` use `compareTo` (not `equals`) for uniqueness, so you can get a set containing two "equal" elements or silently losing one. `BigDecimal` is the classic case: `new BigDecimal("1.0").equals(new BigDecimal("1.00"))` is false but `compareTo` returns 0.

---

## 8. Immutability — 🟠 `[REAL]` (LinkedIn prep checklist, R1 source)

### Interview Answer
> "An immutable object's state can't change after construction. To build one: make the class `final` so it can't be subclassed, make all fields `private final`, don't provide setters, set everything in the constructor, and — the part people forget — **defensively copy any mutable field on both the way in and the way out**."

### Code
```java
public final class Order {                              // 1. final class
    private final String id;                            // 2. private final fields
    private final List<Item> items;                     //    (mutable type!)
    private final Date createdAt;                       //    (mutable type!)

    public Order(String id, List<Item> items, Date createdAt) {
        this.id = id;
        this.items = List.copyOf(items);                // 3. defensive copy IN
        this.createdAt = new Date(createdAt.getTime()); //    else caller mutates our state
    }

    public List<Item> getItems() { return items; }      // 4. already unmodifiable
    public Date getCreatedAt() { return new Date(createdAt.getTime()); } // defensive copy OUT
}
```
**Without the defensive copies the class is not immutable** even though every field is `final` — `final` makes the *reference* unchangeable, not the object it points to. That distinction is the whole question.

### Follow-ups
- `[INFERRED]` Is `final` enough? → No, see above.
- `[INFERRED]` Why is immutability useful in concurrency? → Immutable objects are thread-safe with zero synchronisation; safe publication is guaranteed for `final` fields by the JMM.
- `[INFERRED]` Do records give you immutability? → Shallow immutability — components are final, but a `record Order(List<Item> items)` still hands out the same mutable list. Same defensive-copy discipline applies in a compact constructor.

---

## 9. `static` and `final` — 🟠 `[REAL]` R5, R7

### `static`
Belongs to the class, not an instance. Stored in the class's metadata (Metaspace since Java 8; the static *values* referencing objects live in the heap). Loaded once at class initialisation.

Order of execution when a class loads and is instantiated:
```
static variables + static blocks (once, in source order, at class-init)
 → instance variables + instance blocks (per object, in source order)
 → constructor
```
`[INFERRED]` classic output question — be ready to trace this order.

Static methods can't access instance members, can't be overridden (only **hidden** — see §5), and can't use `this`/`super`.

### `final` — three meanings `[REAL]` R5 asked exactly this framing
| Applied to | Means |
|---|---|
| **Variable** | Assigned once. For references, the *reference* is fixed, the object isn't |
| **Method** | Cannot be overridden |
| **Class** | Cannot be extended (e.g. `String`, `Integer`) |

Bonus for credit: `final` fields have a **JMM guarantee** — if an object is properly constructed (no `this` escaping the constructor), any thread that sees the reference is guaranteed to see correctly-initialised final fields, without synchronisation. That's why immutable objects are safe to publish.

`[INFERRED]` *"finally vs final vs finalize?"* — the standard triple. `finalize()` is deprecated since Java 9 and removed for good reason: non-deterministic, can resurrect objects, delays GC. Use try-with-resources or `Cleaner`.

---

## 10. JVM Memory & Garbage Collection — 🟠 `[REAL]` R1, R7, R9

R7 was asked *which algorithm the collector uses* — so go one level past "it collects unused objects."

### Interview Answer
> "JVM memory splits into per-thread areas — the stack, PC register, native method stack — and shared areas: the heap and Metaspace. Objects live on the heap; local variables and references live on the stack. The heap is generational: new objects go into Eden in the Young generation; a minor GC copies survivors between the two survivor spaces, and after enough cycles they're promoted to Old. Most objects die young, which is what makes generational collection efficient. Since Java 9 the default collector is **G1**, which divides the heap into equal-sized regions and does concurrent marking plus incremental evacuation to hit a pause-time target rather than collecting the whole heap at once."

### The memory map
| Area | Holds | Per |
|---|---|---|
| **Heap — Young (Eden + S0/S1)** | New objects | Shared |
| **Heap — Old/Tenured** | Long-lived, promoted objects | Shared |
| **Metaspace** (replaced PermGen in Java 8) | Class metadata; grows in **native** memory | Shared |
| **Stack** | Frames: locals, operand stack, partial results | Per thread |
| **PC register / native stack** | Current instruction / JNI frames | Per thread |

`StackOverflowError` = stack exhausted (deep/infinite recursion). `OutOfMemoryError: Java heap space` = heap exhausted. `OutOfMemoryError: Metaspace` = classloader leak (classic in app servers with repeated redeploys).

### How GC decides what to collect
**Reachability, not reference counting.** Starting from **GC roots** — active thread stacks, static fields, JNI references — the collector marks everything reachable. Unmarked = garbage. This is why *circular references are collected fine* in Java, unlike naive reference counting.

### Collectors — enough depth for R7's follow-up
| Collector | Model | When |
|---|---|---|
| **Serial** | Single-threaded, stop-the-world | Tiny heaps, containers with 1 CPU |
| **Parallel** | Multi-threaded STW, throughput-optimised | Batch jobs; default pre-Java 9 |
| **G1** (default Java 9+) | Region-based, concurrent mark, incremental evacuation, pause-target driven | Default for services. **This is your answer** |
| **ZGC / Shenandoah** | Concurrent, sub-millisecond pauses, very large heaps | Name-drop only |

### Real Project Example
> "We saw p99 latency spikes every few minutes on a service with a 4 GB heap. GC logs showed long Full GCs because we were caching large response objects that survived into Old gen and fragmented it. We bounded the cache with a TTL, moved it to Redis, and the Full GCs disappeared. I didn't tune a single GC flag — the fix was allocation behaviour, not the collector."

That framing — *"the fix was the allocation, not the flag"* — is exactly the maturity signal interviewers are testing for.

### Common Mistake
- Saying `System.gc()` forces collection. It's a **request**; the JVM may ignore it. Never call it in production code.
- Saying "the object is destroyed when it goes out of scope" — that's C++ RAII, not Java.
- Claiming to have tuned GC when you haven't. They *will* follow up with which flags and what the before/after numbers were.

### Follow-ups
- `[REAL]` R7: *"Which algorithm does the collector use?"* → mark-and-sweep as the base idea; G1 specifically does concurrent marking + evacuation (copying) collection of regions.
- `[INFERRED]` Can you force GC? → No. `System.gc()` is a hint.
- `[INFERRED]` What is a memory leak in Java, given there's a GC? → Objects that are *reachable but useless*: static collections that grow forever, unclosed resources, listeners never deregistered, ThreadLocals in a thread pool. See scenario 7 in file 10.
- `[INFERRED]` Stack vs heap? → Stack: per-thread, LIFO frames, primitives and references, freed automatically on return. Heap: shared, all objects, GC-managed.

---

## 11. Generics — 🟡

Know **usage** and **type erasure**. Skip the wildcard theory rabbit hole.

> "Generics give compile-time type safety and remove casting. They're implemented by **type erasure** — the compiler checks types then erases them to `Object` (or the bound), inserting casts. So at runtime `List<String>` and `List<Integer>` are the same class. That's why you can't do `new T[]`, can't have `instanceof List<String>`, and can't overload on `List<String>` vs `List<Integer>` — same erasure, same signature."

**PECS**, if pushed: *Producer Extends, Consumer Super*. `List<? extends Number>` you can read from; `List<? super Integer>` you can write to.

---

## 12. Wrapper classes & autoboxing — 🟡 (mostly an output-question topic)

```java
Integer a = 127, b = 127;
Integer c = 128, d = 128;
System.out.println(a == b);  // true   — Integer cache: -128..127 are pooled
System.out.println(c == d);  // false  — outside the cache, distinct objects
System.out.println(c.equals(d)); // true
```
The `Integer` cache covers **-128 to 127** by default (upper bound tunable via `-XX:AutoBoxCacheMax`). `Byte`, `Short`, `Long`, `Character` cache the same range; `Boolean` caches both values. `Float`/`Double` cache nothing.

**Interview lesson to state:** never compare boxed types with `==`. And watch for autoboxing NPEs:
```java
Map<String,Integer> m = new HashMap<>();
int x = m.get("missing");   // NullPointerException on unboxing null
```

---

## Quick-fire list — 🟡 know one clean line each

- **Why is Java platform-independent but the JVM platform-dependent?** `[REAL]` R5, R6 → "javac compiles to bytecode, which is the same everywhere. The JVM is the native program that executes it, so there's a different JVM build per OS/architecture. Write once, run anywhere — because the JVM absorbs the difference."
- **Ways to create an object** `[REAL]` R7 → `new`, reflection (`Class.newInstance` / `Constructor.newInstance`), `clone()`, deserialization, factory methods.
- **Advantages of packages** `[REAL]` R6 → namespacing to avoid name clashes, access control (package-private), and organisation/modularity.
- **Can a constructor be inherited?** `[REAL]` R2 → **No.** Constructors aren't inherited; a subclass constructor *invokes* the parent's via `super()` (implicitly if you don't write it).
- **Deep vs shallow copy** 🟡 → Shallow copies field values, so nested mutable objects are shared. Deep copies recursively, so the graphs are independent. `Object.clone()` is shallow by default.
- **Marker interface** 🟡 → No methods; signals a capability to the runtime (`Serializable`, `Cloneable`). Largely superseded by annotations.
- **Access modifiers** `[REAL]` R7 → `private` < default/package-private < `protected` (package + subclasses) < `public`.
- **`this` vs `super`** 🟡 → current instance vs parent. `this()`/`super()` chain constructors and must be the first statement.
