# 07 — JDBC, JPA/Hibernate, Transactions & SQL

Three linked sections. `[REAL]` evidence: R9 opened with *"What is Hibernate and how does it work?"*, R5 covered Hibernate in round 2, R11 noted that **mentioning Hibernate on your resume immediately triggered relationship-mapping questions**, and R9/R12 both included SQL.

---

# PART A — JDBC

## Priority: 🟡 overall — but `PreparedStatement`/SQL injection and connection pooling are 🔴

Most 1–2 YOE candidates never write raw JDBC. You still need it because **it's the layer underneath Hibernate**, and interviewers use it to check you know what the ORM is actually doing.

### The classic flow
```java
String sql = "SELECT id, name, salary FROM employee WHERE dept = ? AND salary > ?";
try (Connection conn = dataSource.getConnection();
     PreparedStatement ps = conn.prepareStatement(sql)) {
    ps.setString(1, dept);
    ps.setBigDecimal(2, minSalary);
    try (ResultSet rs = ps.executeQuery()) {
        List<Employee> out = new ArrayList<>();
        while (rs.next()) {
            out.add(new Employee(rs.getLong("id"), rs.getString("name"), rs.getBigDecimal("salary")));
        }
        return out;
    }
}   // try-with-resources closes ResultSet, Statement, Connection in reverse order
```

### `Statement` vs `PreparedStatement` — 🔴
> "`Statement` concatenates SQL as a string, which is how SQL injection happens. `PreparedStatement` sends the SQL with `?` placeholders and the values separately — the database parses the statement **before** it ever sees the parameter values, so a value can never change the structure of the query. It's also faster on repeated execution because the database caches the parsed and planned statement, and it handles type conversion and escaping for you. I use `PreparedStatement` always, even when there are no parameters."

**The SQL injection demo — be ready to write it:**
```java
// VULNERABLE
String sql = "SELECT * FROM users WHERE email = '" + email + "'";
// email = "x' OR '1'='1"  →  SELECT * FROM users WHERE email = 'x' OR '1'='1'
//                            → returns EVERY user
// email = "x'; DROP TABLE users; --"  → catastrophic

// SAFE
PreparedStatement ps = conn.prepareStatement("SELECT * FROM users WHERE email = ?");
ps.setString(1, email);   // treated as a literal VALUE, never as SQL
```
`[INFERRED]` follow-up: *Does using JPA make you immune?* → **No.** A JPQL or native query built by string concatenation is just as vulnerable. `@Query("... WHERE e.name = '" + ... )` or `entityManager.createQuery("... " + userInput)` are injectable. Named parameters (`:name`) and Spring Data method names are safe. Saying this shows real understanding rather than "the framework protects me."

`[INFERRED]` *Other defences?* → least-privilege DB user, input validation as defence-in-depth, never surfacing raw DB errors to the client.

### `CallableStatement` — 🟡 for stored procedures. `[REAL]` R9 asked about **cursors and triggers** and *why SQL procedures outperform Java for identical tasks* — a service-company/banking flavour:
> "A stored procedure runs inside the database, so it avoids network round trips and moves the computation next to the data. If a task needs several dependent queries, doing it in Java means N round trips plus transferring intermediate result sets over the wire; a procedure does it in one call with no data movement. The trade-off is that procedures are harder to version-control, test, and debug, and they lock you to a vendor — so I'd use one for a genuinely data-heavy bulk operation, not for ordinary business logic."

### Connection pooling — 🔴 (feeds Scenario 2 in file 10)
> "Opening a database connection is expensive — TCP handshake, authentication, session setup — often tens of milliseconds. A pool creates connections once and lends them out, so `getConnection()` is effectively free. Spring Boot ships **HikariCP** by default. The counter-intuitive part is sizing: the default `maximumPoolSize` is 10 and bigger is usually **worse**, because the database has a finite number of cores and disks — beyond that point you're just adding context-switching and lock contention. The pool size should be matched to what the database can actually do concurrently, and the fix for pool exhaustion is almost always a slow query or a leaked connection, not a bigger pool."

Key settings: `maximum-pool-size`, `connection-timeout` (how long a thread waits for a connection before failing), `idle-timeout`, `max-lifetime` (keep it below the DB's own timeout), `leak-detection-threshold` (logs a stack trace when a connection is held too long — invaluable for finding leaks).

---

# PART B — JPA / Hibernate

## Priority map

| Topic | Priority | Evidence |
|---|---|---|
| What is JPA vs Hibernate | 🔴 | `[REAL]` R9 |
| Entity lifecycle + Persistence Context | 🔴 | Explains everything else |
| Dirty checking | 🔴 | The "I never called save()" question |
| Relationship mappings | 🔴 | `[REAL]` R11 — triggered by mentioning Hibernate |
| Lazy vs Eager | 🔴 | Universal |
| **N+1 problem** | 🔴 | Called "the most commonly asked Hibernate question" by 2026 sources |
| First-level cache | 🟠 | Follow-up to persistence context |
| `save()` vs `saveAndFlush()` | 🟠 | Standard |
| JPQL vs native query | 🟠 | Standard |
| `@Transactional` (Part C) | 🔴 | Highest-value annotation |
| Second-level cache | 🟡 | Know it exists, know it's off by default |
| `MultipleBagFetchException`, `@BatchSize` | 🟡 | Great bonus depth |
| Criteria API, custom types, inheritance strategies | 🟢 | Skip |

## 1. JPA vs Hibernate — 🔴 `[REAL]` R9

> "JPA is the **specification** — a set of interfaces and annotations in `jakarta.persistence`. Hibernate is the most common **implementation** of it. In practice I code against JPA — `EntityManager`, `@Entity`, JPQL — so the provider is swappable, and I only drop to Hibernate-specific APIs when I need something the spec doesn't cover. Spring Data JPA sits on top of both and generates repository implementations from interface method names."

Three layers, name them in order: **Spring Data JPA → JPA (spec) → Hibernate (impl) → JDBC → Database.**

## 2. Entity lifecycle & the Persistence Context — 🔴

Four states — this is the conceptual core:

| State | Meaning | Tracked by Hibernate? |
|---|---|---|
| **Transient** | `new Employee()` — never been in the DB, no ID | ❌ |
| **Managed / Persistent** | Inside an open persistence context; changes are tracked | ✅ |
| **Detached** | Was managed, but the context closed | ❌ |
| **Removed** | Marked for deletion; DELETE runs at flush | ✅ |

```
new Employee()          → TRANSIENT
 ├─ persist()           → MANAGED
 ├─ find()/query        → MANAGED
 ├─ context closes      → DETACHED
 ├─ merge(detached)     → returns a NEW MANAGED copy (the argument stays detached!)
 └─ remove()            → REMOVED → DELETE at flush
```

**The Persistence Context** is a first-level cache and a unit of work, scoped to the transaction. It gives you:
1. **Identity guarantee** — `find(Employee.class, 1L)` twice in one transaction returns the *same object instance*, and the second call doesn't hit the DB.
2. **Dirty checking** — see below.
3. **Write-behind** — SQL is batched and flushed as late as possible.

## 3. Dirty checking — 🔴 (the "why didn't you call save()?" question)

```java
@Transactional
public void giveRaise(Long id, BigDecimal amount) {
    Employee e = repo.findById(id).orElseThrow();
    e.setSalary(e.getSalary().add(amount));
    // NO repo.save(e) — and the UPDATE still runs. Why?
}
```
> "When an entity is loaded, Hibernate keeps a snapshot of its original field values. At flush time — which happens before a query that could be affected, and at commit — it compares the current state to the snapshot and generates an UPDATE for exactly the changed columns. Because the entity is *managed*, calling `save()` is redundant. This is one of the most common interview questions, and the answer is: the transaction boundary is what persists the change, not the `save()` call."

`[INFERRED]` *So when do you need `save()`?* → For a **new** (transient) entity, or a **detached** one you want to reattach via `merge`.

## 4. `save()`, `saveAndFlush()`, `persist()`, `merge()` — 🟠

| Method | Behaviour |
|---|---|
| `persist(e)` | JPA. Makes a transient entity managed. Returns void. Throws if the entity already has an ID |
| `merge(e)` | JPA. Copies a **detached** entity's state into a managed instance and **returns that instance**. The passed object stays detached |
| `save(e)` | Spring Data. `isNew(e) ? persist(e) : merge(e)`. Returns the managed instance |
| `saveAndFlush(e)` | `save()` then immediately `flush()` — pushes SQL to the DB now |
| `flush()` | Synchronises the persistence context to the DB. **Does not commit** |

**The `merge` trap** `[INFERRED]` — very good to know:
```java
Employee detached = ...;
repo.save(detached);              // returns a managed COPY
detached.setName("changed");      // ❌ modifies the DETACHED object — never persisted
Employee managed = repo.save(detached);
managed.setName("changed");       // ✅ correct — always use the return value
```

**When do you actually need `saveAndFlush()`?** → When you need the DB to see the row before the transaction commits: to read back a DB-generated value, to force a constraint violation to surface at a point you can handle it, or before a native query that must see the change. Otherwise let Hibernate batch.

**flush vs commit** — say it clearly: *"flush pushes SQL to the database; commit ends the transaction. A flush without commit is still rollback-able."*

## 5. Relationships — 🔴 `[REAL]` R11

```java
@Entity
public class Employee {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)          // ALWAYS make @ManyToOne lazy explicitly
    @JoinColumn(name = "dept_id")                // FK lives on THIS table — owning side
    private Department department;

    @OneToOne(fetch = FetchType.LAZY, cascade = CascadeType.ALL, orphanRemoval = true)
    @JoinColumn(name = "profile_id")
    private Profile profile;
}

@Entity
public class Department {
    @Id private Long id;

    @OneToMany(mappedBy = "department",          // mappedBy = INVERSE side; no FK column here
               cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Employee> employees = new ArrayList<>();

    @ManyToMany
    @JoinTable(name = "dept_project",
               joinColumns = @JoinColumn(name = "dept_id"),
               inverseJoinColumns = @JoinColumn(name = "project_id"))
    private Set<Project> projects = new HashSet<>();
}
```

**Owning side vs inverse side** — the single most useful concept here:
> "The owning side is the one holding the foreign key; it's the side Hibernate reads when deciding what SQL to write. `mappedBy` marks the **inverse** side, which is read-only for persistence purposes. That's why adding an employee to `department.getEmployees()` without also setting `employee.setDepartment(dept)` silently persists nothing — you updated the inverse side only. I always write a helper method that sets both sides."

```java
public void addEmployee(Employee e) {     // keeps both sides in sync
    employees.add(e);
    e.setDepartment(this);
}
```

**Default fetch types — memorise this table, it's asked directly:**

| Relationship | Default fetch |
|---|---|
| `@OneToOne` | **EAGER** |
| `@ManyToOne` | **EAGER** |
| `@OneToMany` | LAZY |
| `@ManyToMany` | LAZY |

> "The to-one defaults being eager is a real problem — every `findById` on an Employee also loads the Department, and if Department has eager relations you can cascade into loading half the database. I set `fetch = LAZY` explicitly on every to-one association and fetch what I need per query with a join fetch."

**`@ManyToMany` caveat** 🟡: use `Set`, not `List` (a `List` causes Hibernate to delete and re-insert all join rows on any change), and prefer modelling the join table as its own entity when it needs extra columns like `assignedAt`.

## 6. Lazy vs Eager and `LazyInitializationException` — 🔴

> "Lazy loading fetches an association only when you first access it — Hibernate injects a proxy in its place. Eager loads it immediately with the parent. I default to lazy everywhere, because eager is a **compile-time, global** decision baked into the entity that you cannot undo per query, whereas lazy can always be upgraded to eager for a specific query with a join fetch. Lazy can be overridden; eager cannot."

**`LazyInitializationException`:**
```java
public EmployeeDto get(Long id) {          // no @Transactional
    Employee e = repo.findById(id).orElseThrow();
}                                          // ← persistence context CLOSES here
// later, in the controller or Jackson serialization:
e.getDepartment().getName();               // 💥 LazyInitializationException
```
> "It means you touched a lazy proxy after the persistence context closed. The wrong fixes are switching the relation to EAGER — which pessimises every query — or enabling open-session-in-view, which keeps the session open through view rendering and is an anti-pattern for APIs because it holds a database connection for the entire request and hides N+1 problems. The right fix is to fetch what you need inside the transaction: a `JOIN FETCH` query, an `@EntityGraph`, or — best — projecting directly into a DTO so you never hand a proxy to the serialiser."

Note: **Spring Boot enables OSIV by default** and logs a warning. Saying `spring.jpa.open-in-view=false` and explaining why is a strong signal.

## 7. The N+1 problem — 🔴 **the highest-value question in this file**

### Interview Answer
> "N+1 is when loading N parent entities triggers one query for the parents plus one additional query per parent to load its association — so 1 + N round trips where one join would do. It usually appears when a lazy collection is accessed inside a loop. I fix it with a `JOIN FETCH` in JPQL or an `@EntityGraph`, so the association comes back in the same query. For a to-one association across many parents, `@BatchSize` is a good middle ground: it turns N queries into N/batchSize using an `IN` clause."

### The demonstration
```java
List<Department> depts = deptRepo.findAll();        // 1 query
for (Department d : depts) {
    System.out.println(d.getEmployees().size());    // 1 query PER department → N queries
}
// 100 departments → 101 queries → ~1 s of pure network round-trip time
```

### The fixes
```java
// 1. JOIN FETCH — best when you need the full entity graph
@Query("SELECT DISTINCT d FROM Department d LEFT JOIN FETCH d.employees")
List<Department> findAllWithEmployees();
// DISTINCT is needed because the join multiplies parent rows

// 2. @EntityGraph — declarative, no JPQL
@EntityGraph(attributePaths = {"employees"})
List<Department> findAll();

// 3. @BatchSize — turns N queries into N/10 (IN clause). Good for to-one relations
@OneToMany(mappedBy = "department") @BatchSize(size = 10)
private List<Employee> employees;

// 4. DTO projection — best when you only need a few columns
@Query("SELECT new com.app.dto.DeptSummary(d.name, COUNT(e)) " +
       "FROM Department d LEFT JOIN d.employees e GROUP BY d.name")
List<DeptSummary> findSummaries();
```

### How you'd *detect* it — this is what separates real experience
> "Turn on SQL logging in dev — `spring.jpa.show-sql` or better, `logging.level.org.hibernate.SQL=DEBUG` — and watch the query count for a single endpoint. Even better, I've used a tool that asserts a maximum query count per test so a regression fails the build. In production it shows up as an endpoint whose latency scales linearly with result-set size."

**Common mistake.** Saying "I'd make it EAGER." That doesn't fix N+1 — Hibernate still issues per-parent selects unless it can use a join, and now you pay the cost on *every* query. Say join fetch.

**`MultipleBagFetchException`** 🟡, worth knowing as a bonus: you cannot `JOIN FETCH` two `List` collections in one query — Hibernate can't build the cartesian product into two bags. Fix by changing them to `Set`, or by fetching one collection per query with `@BatchSize`.

## 8. Caches — 🟠 / 🟡

| | First-level (L1) | Second-level (L2) |
|---|---|---|
| Scope | Persistence context / transaction | SessionFactory — shared across sessions & requests |
| Enabled | **Always on, cannot be disabled** | **Off by default** — opt in |
| Provider | Built into Hibernate | EhCache, Caffeine, Hazelcast, Infinispan |
| Holds | Entity instances by ID | Entity data, plus optional query cache |

> "L1 is the persistence context itself — that's why two `findById` calls in one transaction produce one SQL statement. L2 is a shared cache across transactions, off by default, and you enable it per entity with `@Cache`. I'd only use L2 for genuinely read-mostly reference data — country lists, product categories. For anything that changes, invalidation across multiple application instances gets hard fast, and I'd usually reach for an explicit Redis cache at the service layer instead, where the invalidation policy is visible in my own code rather than implicit in the ORM."

## 9. JPQL vs native query vs Spring Data derived queries — 🟠

```java
// Derived query — Spring Data parses the METHOD NAME. Best for simple cases
List<Employee> findByDepartmentNameAndSalaryGreaterThanOrderBySalaryDesc(String dept, BigDecimal min);

// JPQL — operates on ENTITIES and FIELDS, not tables and columns. Portable
@Query("SELECT e FROM Employee e WHERE e.department.name = :dept AND e.salary > :min")
List<Employee> search(@Param("dept") String dept, @Param("min") BigDecimal min);

// Native — real SQL. Use for vendor features (window functions, CTEs, hints)
@Query(value = "SELECT * FROM employee WHERE salary > (SELECT AVG(salary) FROM employee)",
       nativeQuery = true)
List<Employee> findAboveAverage();

// Modifying query — needs both annotations
@Modifying(clearAutomatically = true)
@Query("UPDATE Employee e SET e.status = 'INACTIVE' WHERE e.lastLogin < :cutoff")
int deactivateStale(@Param("cutoff") LocalDate cutoff);
```
> "JPQL is portable and type-checked against the entity model, so it's my default. I go native when I need something JPQL can't express — window functions, CTEs, `ON CONFLICT` — accepting that I've tied that query to one database. And derived query methods are great until the name gets long; past three conditions I switch to `@Query` for readability."

**`@Modifying` gotcha** `[INFERRED]`: bulk update/delete queries **bypass the persistence context** — entities already loaded keep their stale values and dirty checking may overwrite your bulk update. `clearAutomatically = true` clears the context afterwards.

---

# PART C — Transactions

## 1. ACID — 🔴
| | Meaning |
|---|---|
| **Atomicity** | All operations succeed or none do |
| **Consistency** | The DB moves from one valid state to another; constraints hold |
| **Isolation** | Concurrent transactions don't corrupt each other |
| **Durability** | Once committed, it survives a crash (write-ahead log) |

## 2. `@Transactional` — 🔴

```java
@Transactional(propagation = Propagation.REQUIRED,
               isolation   = Isolation.READ_COMMITTED,
               timeout     = 5,
               rollbackFor = Exception.class)
public void transfer(Long from, Long to, BigDecimal amount) { ... }
```

### Internal flow — the answer to "how does it work"
```
Caller → AOP PROXY (created by a BeanPostProcessor, file 05 §4)
 → TransactionInterceptor
 → PlatformTransactionManager.getTransaction()
      - binds a Connection (and EntityManager) to the current thread via ThreadLocal
      - conn.setAutoCommit(false)
 → your method body runs
      - repository calls reuse the SAME thread-bound connection
 → on normal return: flush persistence context → conn.commit()
 → on RuntimeException/Error: conn.rollback()
 → release the connection back to the pool, unbind the ThreadLocal
```

### **The three traps that get asked** — 🔴

**Trap 1 — default rollback is only for unchecked exceptions.**
```java
@Transactional
public void process() throws IOException {
    repo.save(entity);
    throw new IOException("boom");   // ❌ CHECKED → transaction COMMITS anyway
}
```
> "By default Spring rolls back on `RuntimeException` and `Error`, but **commits** on checked exceptions. That's a Java-EE-era convention and it surprises people constantly. If a checked exception must roll back, I set `rollbackFor = Exception.class`."

**Trap 2 — self-invocation.** Same proxy limitation as file 05 §5. `this.method()` bypasses the proxy, so `@Transactional` silently does nothing. Also: `@Transactional` on a `private`, `final`, or `static` method does nothing.

**Trap 3 — swallowing the exception.**
```java
@Transactional
public void process() {
    try { riskyOperation(); }
    catch (Exception e) { log.error("failed", e); }   // ❌ rollback-only is already set
    repo.save(other);
}   // → UnexpectedRollbackException at commit
```
> "Once an inner transactional call fails, the transaction is marked **rollback-only**. Catching the exception doesn't undo that mark, so the code continues but the final commit throws `UnexpectedRollbackException`. This is exactly the `@Transactional is there but rollback isn't happening` scenario — the fix is to not swallow exceptions inside a transaction, or to use `Propagation.REQUIRES_NEW` for the part that's allowed to fail independently."

That last one is `[REAL]`-adjacent — it's on the R16 scenario list verbatim.

## 3. Propagation — 🔴

| Propagation | If a transaction exists | If none exists |
|---|---|---|
| **REQUIRED** (default) | Join it | Create one |
| **REQUIRES_NEW** | **Suspend** it, create a new independent one | Create one |
| SUPPORTS | Join it | Run non-transactionally |
| NOT_SUPPORTED | Suspend it, run non-transactionally | Run non-transactionally |
| MANDATORY | Join it | **Throw** |
| NEVER | **Throw** | Run non-transactionally |
| NESTED | Create a **savepoint** | Create one |

**The one that matters — `REQUIRES_NEW`:**
> "The case I've used it for is audit logging. If the main business transaction rolls back I still want the audit record. With `REQUIRED` the audit insert is part of the same transaction and disappears with it; with `REQUIRES_NEW` the audit runs in its own transaction and commits independently. The caution is that it takes a **second connection from the pool** while the first is still held — so a `REQUIRES_NEW` inside a loop is a fast route to pool exhaustion, which links straight to the connection-pool scenario."

`NESTED` uses savepoints and requires JDBC support; a nested rollback returns to the savepoint rather than killing the outer transaction. Know it exists; it's rarely used.

## 4. Isolation levels and the read phenomena — 🔴

| Level | Dirty read | Non-repeatable read | Phantom read |
|---|---|---|---|
| READ_UNCOMMITTED | ✅ possible | ✅ | ✅ |
| **READ_COMMITTED** | ❌ | ✅ | ✅ |
| **REPEATABLE_READ** | ❌ | ❌ | ✅ (prevented in InnoDB via gap locks) |
| SERIALIZABLE | ❌ | ❌ | ❌ |

**Define the three phenomena precisely — this is asked directly:**
- **Dirty read** — you read a row another transaction has written but **not yet committed**. If it rolls back, you acted on data that never existed.
- **Non-repeatable read** — you read the *same row* twice in one transaction and get different values, because another transaction **updated and committed** in between.
- **Phantom read** — you run the *same query* twice and the second run returns **new rows**, because another transaction inserted matching rows.

> "The distinction people blur: non-repeatable read is about a **row's values changing**; phantom is about the **set of rows changing**. Defaults matter too — PostgreSQL and Oracle default to READ_COMMITTED, MySQL InnoDB defaults to REPEATABLE_READ. I leave the default alone in almost every case; higher isolation means more locking and less concurrency, and for the cases that genuinely need it I use optimistic locking with a version column rather than raising the isolation level globally."

## 5. `[REAL]`-style scenario: "Money is deducted but the second operation fails — what happens?"

> "If both operations are inside one `@Transactional` method, nothing is lost: the debit was never committed, and the rollback discards it. The database returns to its pre-transaction state and the caller gets an error. That's atomicity doing its job.
>
> Where it gets interesting is when the two operations aren't in the same transaction — for example the debit is in my database and the credit is a call to a **different microservice**. There's no distributed transaction across an HTTP call, so I can't roll back the remote side. Then I'd use a **Saga**: the debit commits, and if the credit fails I execute a compensating transaction that refunds it. To make that reliable I'd use the **outbox pattern** — write the debit and an 'initiate credit' event in the same local transaction, and have a relay publish the event — so I never end up in the state where the debit committed but the event was lost.
>
> The other trap is doing the external call *inside* the transaction: if I call the payment gateway inside `@Transactional` and my commit then fails, the money moved but my record didn't. So external calls belong outside the transaction boundary, with idempotency to handle retries."

That answer covers atomicity, distributed transactions, Saga, the outbox pattern, and transaction-boundary design. It's one of the highest-scoring answers you can give at this level.

---

# PART D — SQL

## Priority: 🔴 — cheap to prepare, always asked, and easy to lose points on

### Core clause order (know that execution order ≠ written order)
```
Written:   SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY → LIMIT
Executed:  FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT
```
> "That execution order explains two things people get wrong: `WHERE` can't reference an aggregate, because it runs before grouping — that's what `HAVING` is for. And a column alias defined in `SELECT` can't be used in `WHERE`, but *can* be used in `ORDER BY`, because `ORDER BY` runs after `SELECT`."

**`WHERE` vs `HAVING`:** `WHERE` filters **rows before** grouping; `HAVING` filters **groups after** aggregation. Filter in `WHERE` whenever you can — it reduces the rows that need grouping.

### Joins
| Join | Returns |
|---|---|
| `INNER JOIN` | Only matching rows in both |
| `LEFT JOIN` | All left rows + matches; NULLs where no match |
| `RIGHT JOIN` | All right rows + matches |
| `FULL OUTER JOIN` | All rows from both |
| `CROSS JOIN` | Cartesian product |
| **Self join** | A table joined to itself (employee → manager) |

**The trap:** putting a right-table condition in the `WHERE` of a `LEFT JOIN` silently turns it into an inner join, because `NULL > 5` is never true.
```sql
-- WRONG: filters out the unmatched rows you were trying to keep
SELECT c.name, o.id FROM customer c LEFT JOIN orders o ON c.id = o.customer_id
WHERE o.amount > 100;
-- RIGHT: put the condition in the ON clause
SELECT c.name, o.id FROM customer c LEFT JOIN orders o ON c.id = o.customer_id AND o.amount > 100;
```

---

## The query bank — with logic, not just answers

### Q1 — Second highest salary — 🔴 `[REAL]` (on the 2026 LinkedIn checklist; a perennial)

```sql
-- A. Subquery — the "max below the max". Returns NULL if there's no second.
SELECT MAX(salary) AS second_highest
FROM employee
WHERE salary < (SELECT MAX(salary) FROM employee);

-- B. LIMIT/OFFSET — must use DISTINCT or ties give a wrong answer
SELECT DISTINCT salary FROM employee ORDER BY salary DESC LIMIT 1 OFFSET 1;

-- C. Window function — generalises to Nth and is the modern expected answer
SELECT salary FROM (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM employee
) t WHERE rnk = 2;
```
**Logic.** (A) find the highest, then the highest strictly below it — duplicates of the top salary collapse naturally. (B) sort descending and skip one — but without `DISTINCT`, two employees on the top salary make row 2 still the highest. (C) rank the salaries and pick rank 2.

**The follow-up that decides the answer:** *"What if two people share the highest salary?"*
> "That's why I'd use `DENSE_RANK` rather than `ROW_NUMBER`. `ROW_NUMBER` assigns 1,2,3 regardless of ties, so with two employees at 100k the 'second highest salary' would come back as 100k. `DENSE_RANK` gives 1,1,2 — so rank 2 is the genuinely second-*distinct* salary. `RANK` gives 1,1,3 and would skip. Which one is correct depends on whether they're asking for the second-highest **salary** or the second-highest-**paid employee** — I'd clarify that."

**That clarifying question is worth more than the query.** Ask it out loud in the interview.

### Q2 — Nth highest salary — 🔴
```sql
SELECT salary FROM (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk FROM employee
) t WHERE rnk = :n;
```

### Q3 — Highest-paid employee per department — 🔴 (the modern favourite)
```sql
-- Window function: top-N-per-group. Recognise this PATTERN, it recurs constantly.
SELECT name, dept_id, salary FROM (
    SELECT name, dept_id, salary,
           DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rnk
    FROM employee
) t WHERE rnk = 1;

-- Correlated subquery (works without window functions)
SELECT e.name, e.dept_id, e.salary FROM employee e
WHERE e.salary = (SELECT MAX(salary) FROM employee WHERE dept_id = e.dept_id);
```
**Logic.** `PARTITION BY` restarts the ranking for each department — that's the entire trick. Change `rnk = 1` to `rnk <= 3` for top-3-per-department, and to `rnk = 2` for second-highest-per-department. One pattern, three questions.

### Q4 — Find duplicate records — 🔴
```sql
SELECT email, COUNT(*) AS cnt
FROM users GROUP BY email HAVING COUNT(*) > 1;

-- With the full rows:
SELECT * FROM users
WHERE email IN (SELECT email FROM users GROUP BY email HAVING COUNT(*) > 1);
```

### Q5 — Delete duplicates, keeping one — 🔴
```sql
-- Keep the lowest id
DELETE FROM users WHERE id NOT IN (
    SELECT min_id FROM (SELECT MIN(id) AS min_id FROM users GROUP BY email) AS t
);
-- The extra derived-table wrapper is required in MySQL: you can't read the table
-- you're deleting from in a subquery. Mentioning that scores real points.

-- Window-function version (PostgreSQL / SQL Server / MySQL 8+)
WITH ranked AS (
    SELECT id, ROW_NUMBER() OVER (PARTITION BY email ORDER BY id) AS rn FROM users
)
DELETE FROM users WHERE id IN (SELECT id FROM ranked WHERE rn > 1);
```
Here `ROW_NUMBER` is correct rather than `DENSE_RANK` — you want to keep exactly one row per group.

### Q6 — Employees who never placed an order (anti-join) — 🔴
```sql
-- LEFT JOIN + IS NULL
SELECT c.id, c.name FROM customer c
LEFT JOIN orders o ON c.id = o.customer_id
WHERE o.id IS NULL;

-- NOT EXISTS — usually the best plan, and NULL-safe
SELECT c.id, c.name FROM customer c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id);
```
`[INFERRED]` follow-up: *`NOT IN` vs `NOT EXISTS`?* → **`NOT IN` returns zero rows if the subquery contains a single NULL**, because `x NOT IN (1, NULL)` evaluates to UNKNOWN. `NOT EXISTS` is unaffected. Knowing this is a genuine senior-flavoured point.

### Q7 — Count employees per department, including empty departments — 🔴
```sql
SELECT d.name, COUNT(e.id) AS employee_count       -- COUNT(e.id), not COUNT(*)
FROM department d
LEFT JOIN employee e ON e.dept_id = d.id
GROUP BY d.id, d.name
ORDER BY employee_count DESC;
```
**The trap:** `COUNT(*)` counts rows, so a department with no employees returns 1 (the row with NULLs). `COUNT(e.id)` ignores NULLs and correctly returns 0.

### Q8 — Employees earning more than their department average — 🟠
```sql
SELECT e.name, e.salary, e.dept_id FROM employee e
WHERE e.salary > (SELECT AVG(salary) FROM employee WHERE dept_id = e.dept_id);

-- Window-function version: one pass instead of a correlated subquery per row
SELECT name, salary, dept_id FROM (
    SELECT name, salary, dept_id, AVG(salary) OVER (PARTITION BY dept_id) AS dept_avg
    FROM employee
) t WHERE salary > dept_avg;
```

### Q9 — Latest record per user — 🔴 (extremely common in real systems)
```sql
SELECT * FROM (
    SELECT o.*, ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY created_at DESC) AS rn
    FROM orders o
) t WHERE rn = 1;
```
Same top-N-per-group pattern as Q3. `ROW_NUMBER` here because you want exactly one row even if two orders share a timestamp.

### Q10 — Top N records — 🟠
```sql
SELECT * FROM employee ORDER BY salary DESC LIMIT 5;              -- MySQL/PostgreSQL
SELECT TOP 5 * FROM employee ORDER BY salary DESC;                -- SQL Server
SELECT * FROM employee ORDER BY salary DESC FETCH FIRST 5 ROWS ONLY;  -- ANSI
```

### Q11 — Find missing records / gaps — 🟠 `[REAL]` R12 (EPAM asked the Java version)
```sql
-- IDs present in a reference table but missing in the target
SELECT r.id FROM reference r LEFT JOIN target t ON r.id = t.id WHERE t.id IS NULL;

-- Gaps in a sequence, using a self-join on the next value
SELECT a.id + 1 AS gap_start
FROM seq a
WHERE NOT EXISTS (SELECT 1 FROM seq b WHERE b.id = a.id + 1)
  AND a.id < (SELECT MAX(id) FROM seq);
```

### Q12 — Self join: employee and manager — 🟠
```sql
SELECT e.name AS employee, m.name AS manager
FROM employee e
LEFT JOIN employee m ON e.manager_id = m.id;   -- LEFT so the CEO (no manager) is included
```

### Q13 — CTE example — 🟡
```sql
WITH dept_avg AS (
    SELECT dept_id, AVG(salary) AS avg_sal FROM employee GROUP BY dept_id
)
SELECT e.name, e.salary, d.avg_sal
FROM employee e JOIN dept_avg d ON e.dept_id = d.dept_id
WHERE e.salary > d.avg_sal;
```
> "A CTE is a named subquery defined up front with `WITH`. I use it for readability when a query has several stages, and it's required for recursive queries like walking an org hierarchy. It's not automatically faster than a subquery — in most engines it's a readability tool, and in some older PostgreSQL versions it acted as an optimisation fence."

---

## Indexes and query optimisation — 🔴

### What an index is
> "An index is a separate data structure — usually a B+ tree — that keeps a sorted copy of one or more columns with pointers to the rows. It turns a full table scan, O(n), into a tree traversal, O(log n). The cost is that every INSERT, UPDATE and DELETE must maintain it, plus storage — so indexes speed up reads and slow down writes. I index columns used in `WHERE`, `JOIN` conditions, and `ORDER BY`."

### The things that make an index *not* be used — this is the real question
```sql
-- ❌ Function on the indexed column — index unusable
WHERE YEAR(created_at) = 2026
-- ✅ Rewrite as a range
WHERE created_at >= '2026-01-01' AND created_at < '2027-01-01'

-- ❌ Leading wildcard
WHERE name LIKE '%smith'
-- ✅ Trailing wildcard can use the index
WHERE name LIKE 'smith%'

-- ❌ Implicit type conversion (indexed varchar compared to a number)
WHERE phone = 9999999999
-- ✅
WHERE phone = '9999999999'
```

**Composite index left-prefix rule** — a strong point to make:
> "An index on `(dept_id, salary)` can serve a query filtering on `dept_id`, or on `dept_id AND salary`, but **not** one filtering only on `salary` — because the tree is sorted by `dept_id` first. That's the leftmost-prefix rule, and it's why column order in a composite index matters. A **covering index** is one that contains every column the query needs, so the database answers from the index alone without touching the table."

### The optimisation checklist (answer to "how do you optimise a slow query")
1. **`EXPLAIN` / `EXPLAIN ANALYZE` first** — never guess. Look for full table scans, the row-count estimate, and the join order.
2. Add or fix indexes on `WHERE`/`JOIN`/`ORDER BY` columns; check the leftmost-prefix rule.
3. Remove index-defeating predicates (functions, leading wildcards, type mismatches).
4. `SELECT` only the columns you need — enables covering indexes, cuts network transfer.
5. Rewrite correlated subqueries as joins or window functions.
6. Check that statistics are current — a stale plan can pick a terrible join order.
7. Paginate; avoid large `OFFSET` (keyset pagination instead).
8. Only then consider denormalisation, materialised views, or caching.

## Keys, constraints, normalization — 🟠

| Constraint | Meaning |
|---|---|
| `PRIMARY KEY` | Unique + NOT NULL; one per table; usually clustered |
| `FOREIGN KEY` | References a PK in another table; enforces referential integrity |
| `UNIQUE` | No duplicates; **allows NULLs** (multiple, in most engines) |
| `NOT NULL` / `CHECK` / `DEFAULT` | Value-level rules |

**Primary key vs unique key** — the distinction they want: a PK is unique **and** non-null, there's exactly one per table, and it typically determines physical row order. A unique key permits NULLs and you can have many.

**Normalization:**
- **1NF** — atomic values, no repeating groups.
- **2NF** — 1NF + no partial dependency on part of a composite key.
- **3NF** — 2NF + no transitive dependency (non-key columns depend only on the key).

> "In practice I design to 3NF and denormalise deliberately where read performance demands it — for example storing an order's total rather than recomputing it from line items every time. Normalisation eliminates update anomalies and redundancy; denormalisation trades write complexity and consistency risk for read speed. The point is that it should be a conscious decision with a reason, not an accident."

**SQL vs NoSQL** `[REAL]` R9:
> "I'd choose relational when the data is structured with real relationships, I need multi-row ACID transactions, and the query patterns are varied — which is most business applications. NoSQL when I have a huge volume of a simple access pattern, a flexible or evolving schema, or need horizontal write scaling — session stores, event logs, product catalogues with heterogeneous attributes. For most CRUD backends the default should be relational; 'we might scale later' isn't a reason to give up joins and transactions on day one."
