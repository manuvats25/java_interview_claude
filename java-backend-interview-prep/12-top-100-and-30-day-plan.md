# 12 — Top 100 Questions, Curriculum & 30-Day Plan

---

# PART A — TOP 100 QUESTIONS, RANKED

**How this ranking was built** (not copied from any list): each question was scored on five axes — (1) frequency in my 16 dated reports, (2) importance to backend competence, (3) follow-up potential (how deep an interviewer can push), (4) practical relevance to real work, (5) fit for 1–2 YOE. Questions carrying `[REAL]` evidence are weighted heaviest.

**Tier 1 (1–25) is non-negotiable.** If you only get through one tier, get through that one.

## Tier 1 — Non-negotiable (1–25)

| # | Question | Tag | File |
|---|---|---|---|
| 1 | Explain your project — architecture, your role, what you built | `[REAL]` R1,R4,R9,R10,R11 | 10 |
| 2 | Interface vs abstract class (incl. Java 8 changes) | `[REAL]` R5,R7,R9,R11 | 02 |
| 3 | How does HashMap work internally? | `[REAL]` R7,R9,R11 | 02 |
| 4 | What are the Java 8 features? | `[REAL]` R1,R5,R7,R11 | 03 |
| 5 | Explain the Stream API — intermediate vs terminal operations | `[REAL]` R1 | 03 |
| 6 | What is `@SpringBootApplication` and what happens at startup? | `[REAL]` R5,R11 | 05 |
| 7 | How does Spring Boot auto-configuration work internally? | `[COMMON]` | 05 |
| 8 | Explain one API end-to-end from your project | `[REAL]` R10 | 10 |
| 9 | Overloading vs overriding (+ JVM's role in dynamic dispatch) | `[REAL]` R5,R9 | 02 |
| 10 | `equals()` and `hashCode()` — the contract and why it matters | `[REAL]` (checklist) | 02 |
| 11 | Write a Java 8 stream query on a list of objects | `[REAL]` R2,R4 | 03 |
| 12 | Checked vs unchecked exceptions; write a custom exception | `[REAL]` R4,R7 | 02 |
| 13 | How do you handle exceptions globally in Spring Boot? | `[REAL]` R4 | 06 |
| 14 | HTTP methods — GET/POST/PUT/PATCH/DELETE + idempotency | `[REAL]` R3 | 06 |
| 15 | How does JWT work? Explain your authentication flow | `[REAL]` R1 | 06 |
| 16 | String vs StringBuilder vs StringBuffer + the String pool | `[REAL]` R6,R7 | 02 |
| 17 | `@Transactional` — how it works and when it silently fails | `[COMMON]` | 07 |
| 18 | What is the N+1 problem and how do you fix it? | `[COMMON]` (top Hibernate Q) | 07 |
| 19 | Explain microservices; monolith vs microservices | `[REAL]` R3,R9 | 08 |
| 20 | HashMap vs Hashtable vs ConcurrentHashMap | `[REAL]` R1,R9 | 02 |
| 21 | SQL: second/Nth highest salary; highest per department | `[REAL]` (checklist) | 07 |
| 22 | IoC/DI — and why constructor injection? | `[COMMON]` | 05 |
| 23 | Your API is suddenly slow — how do you debug it? | `[REAL]` R15 | 10 |
| 24 | Lazy vs eager loading; `LazyInitializationException` | `[COMMON]` | 07 |
| 25 | Spring vs Spring Boot; Spring MVC vs Spring Boot | `[REAL]` R9,R11 | 05 |

## Tier 2 — High priority (26–55)

| # | Question | Tag | File |
|---|---|---|---|
| 26 | `map` vs `flatMap` | `[REAL]` R7 | 03 |
| 27 | Functional interfaces — Predicate/Function/Consumer/Supplier | `[REAL]` R5 | 03 |
| 28 | Method references — the four kinds | `[REAL]` R1 | 03 |
| 29 | `default` and `static` methods in interfaces — why added? | `[REAL]` R1,R7 | 03 |
| 30 | Stereotype annotations and their real differences | `[REAL]` R11 | 05 |
| 31 | `@PathVariable` vs `@RequestParam` vs `@RequestBody` | `[REAL]` R11 | 06 |
| 32 | HTTP status codes; 401 vs 403; what is 204 | `[REAL]` R1 | 06 |
| 33 | ArrayList vs LinkedList — which do you actually use? | `[COMMON]` | 02 |
| 34 | `final` — variable, method, class | `[REAL]` R5,R7 | 02 |
| 35 | `static` keyword; can you override a static method? | `[REAL]` R1 (method hiding) | 02 |
| 36 | Garbage collection — how it works, which collector | `[REAL]` R1,R7,R9 | 02 |
| 37 | JVM memory model — heap, stack, metaspace | `[REAL]` R9 | 02 |
| 38 | What is a thread pool and how does it work? | `[REAL]` R9 | 04 |
| 39 | How do microservices communicate? What is RestTemplate? | `[REAL]` R4 | 08 |
| 40 | Circuit breaker — states, and what happens when a service is down | `[COMMON]` | 08 |
| 41 | `Optional` — and `orElse` vs `orElseGet` | `[REAL]` R11 | 03 |
| 42 | Bean scopes — and why a singleton service must be stateless | `[COMMON]` | 05 |
| 43 | Bean lifecycle, `@PostConstruct`/`@PreDestroy` | `[COMMON]` (checklist) | 05 |
| 44 | Two users update the same record — what happens? | `[REAL]` R9 | 10 |
| 45 | SQL joins — INNER/LEFT/RIGHT + the LEFT JOIN WHERE trap | `[COMMON]` | 07 |
| 46 | Find/delete duplicate records in SQL | `[COMMON]` | 07 |
| 47 | Indexes — how they work and when they're not used | `[COMMON]` | 07 |
| 48 | Immutability — build a custom immutable class | `[COMMON]` (checklist) | 02 |
| 49 | DTO vs Entity — why never expose entities? | `[COMMON]` | 06 |
| 50 | Validation + returning proper error responses | `[COMMON]` | 06 |
| 51 | Connection pool exhausted — causes and fixes | `[REAL]` R16 | 10 |
| 52 | Explain a difficult bug you solved | `[COMMON]` | 10 |
| 53 | Session vs token authentication; where to store the token | `[COMMON]` | 06 |
| 54 | Transaction propagation — REQUIRED vs REQUIRES_NEW | `[COMMON]` | 07 |
| 55 | Isolation levels; dirty/non-repeatable/phantom reads | `[COMMON]` | 07 |
| 56 | `synchronized` vs `volatile` vs Atomic | `[COMMON]` | 04 |
| 57 | Comparable vs Comparator | `[COMMON]` | 02 |
| 58 | `groupingBy` with downstream collectors | `[COMMON]` | 03 |
| 59 | Records — what and when (JPA entity? no) | `[COMMON]` | 03 |
| 60 | API Gateway — what it does and why | `[COMMON]` | 08 |

## Tier 3 — Should know (61–85)

| # | Question | File |
|---|---|---|
| 61 | Service discovery / Eureka | 08 |
| 62 | Saga pattern (definition level) `[REAL]` R3 | 08 |
| 63 | `PreparedStatement` vs `Statement`; SQL injection | 07 |
| 64 | Persistence context, dirty checking, `save` vs `saveAndFlush` | 07 |
| 65 | Relationship mappings + owning vs inverse side `[REAL]` R11 | 07 |
| 66 | JPQL vs native query vs derived queries | 07 |
| 67 | Pagination, sorting, filtering (+ why `Page` costs a COUNT) | 06 |
| 68 | API versioning strategies | 06 |
| 69 | Profiles and externalised configuration | 05 |
| 70 | Actuator — which endpoints, and securing them | 05 |
| 71 | Logging — SLF4J, levels, correlation IDs `[REAL]` R9 | 05 |
| 72 | AOP and the proxy self-invocation problem `[REAL]` R11 | 05 |
| 73 | `@Qualifier` vs `@Primary`; circular dependencies | 05 |
| 74 | `@Bean` vs `@Component`; `@Configuration` proxying | 05 |
| 75 | Deadlock — cause, prevention, detection | 04 |
| 76 | `Runnable` vs `Callable`; `Future` vs `CompletableFuture` | 04 |
| 77 | Race conditions and how you'd fix one across instances | 04 |
| 78 | Generics and type erasure | 02 |
| 79 | Integer cache / autoboxing traps | 02 |
| 80 | Fail-fast iterators and `ConcurrentModificationException` | 02 |
| 81 | GROUP BY vs HAVING; SQL execution order | 07 |
| 82 | Normalization (1NF/2NF/3NF) and when to denormalise | 07 |
| 83 | SQL vs NoSQL — how you'd choose `[REAL]` R9 | 07 |
| 84 | Redis caching — cache-aside, TTL, invalidation | 08 |
| 85 | Why is Java platform-independent but the JVM isn't? `[REAL]` R5,R6 | 02 |

## Tier 4 — Good to know (86–100)

| # | Question | File |
|---|---|---|
| 86 | Java 17 — records, sealed classes, switch expressions `[REAL]` R13 | 03 |
| 87 | Virtual threads — the model, conceptually | 03 |
| 88 | `reduce` vs `collect`; when `parallelStream` hurts | 03 |
| 89 | `ThreadLocal` and the thread-pool leak | 04 |
| 90 | `wait`/`notify`; print even-odd with two threads | 04 |
| 91 | `ReentrantLock` vs `synchronized` | 04 |
| 92 | First/second-level cache in Hibernate | 07 |
| 93 | Distributed tracing / correlation IDs | 08 |
| 94 | Centralized configuration | 08 |
| 95 | Kafka basics — **only if on your resume** | 08 |
| 96 | Idempotency key implementation | 10 |
| 97 | Memory leak investigation | 10 |
| 98 | Deep vs shallow copy | 02 |
| 99 | Design patterns: Singleton, Factory, Builder, Strategy | — |
| 100 | Testing approach — unit, slice, Testcontainers | 10 |

---

# PART B — The 10-Phase Curriculum

Each phase: **what to learn → what NOT to learn yet → practice → project connection → mock questions.**

### Phase 1 — Core Java (file 02)
- **Learn:** OOP applied (not defined) · interface vs abstract class · overloading/overriding/hiding · String & the pool · `equals`/`hashCode` · exceptions · collections + HashMap internals · `static`/`final` · immutability · JVM memory & GC basics.
- **Don't learn yet:** reflection, serialization internals, ClassLoader depth, `finalize`, custom generics with wildcards.
- **Practice:** output questions O1–O20 in file 11. Write an immutable class and a correct `equals`/`hashCode` from memory.
- **Project connection:** find one place in your code where a collection choice mattered.
- **Mock:** Round 1 in file 13.

### Phase 2 — Java 8+ (file 03)
- **Learn:** lambdas · the 4 functional interfaces · method references · streams end-to-end · `groupingBy` + downstream collectors · `map` vs `flatMap` · `Optional` · `default` methods · records.
- **Don't learn yet:** custom collectors, `Spliterator`, reactive streams, sealed-class edge semantics.
- **Practice:** all 7 worked stream problems in file 03, coded from scratch without looking. Then re-solve each with a plain loop and state which you'd ship.
- **Project connection:** find a loop in your codebase you could rewrite as a stream — and one you *shouldn't*.
- **Mock:** Round 1.

### Phase 3 — Spring + Spring Boot (file 05)
- **Learn:** IoC/DI + constructor injection · stereotype annotations · bean scopes & lifecycle · `@SpringBootApplication` → startup flow · auto-configuration internals · AOP/proxy self-invocation · profiles & config · Actuator · logging.
- **Don't learn yet:** custom starters, `BeanFactoryPostProcessor`, WebFlux, Spring Batch.
- **Practice:** run your app with `--debug`, read the Condition Evaluation Report, and find one auto-configuration that backed off because of your own bean.
- **Project connection:** be able to name every starter in your `pom.xml` and what it brings.
- **Mock:** Round 2.

### Phase 4 — REST APIs (file 06 Part A)
- **Learn:** REST principles · methods + idempotency · status codes · request mapping annotations · `ResponseEntity` · DTOs · validation · `@RestControllerAdvice` · pagination · versioning · "design an API".
- **Don't learn yet:** HATEOAS, GraphQL, gRPC, OpenAPI generation depth.
- **Practice:** `[REAL]` R8's exercise — build a full CRUD resource in Spring Boot in under 30 minutes, from an empty project.
- **Project connection:** write out your error-response contract.
- **Mock:** Round 4.

### Phase 5 — SQL + JPA/Hibernate (file 07)
- **Learn:** the 13 queries in file 07 Part D · joins · indexes · window functions for top-N-per-group · entity lifecycle · dirty checking · relationships & owning side · lazy/eager · N+1 · `@Transactional` propagation & isolation.
- **Don't learn yet:** Criteria API, custom Hibernate types, second-level cache configuration, database internals.
- **Practice:** write all 13 queries by hand. Then turn on SQL logging in your project and count the queries for one endpoint.
- **Project connection:** find (or confirm the absence of) an N+1 in your own code. This gives you a real story.
- **Mock:** Round 3.

### Phase 6 — Spring Security + JWT (file 06 Part B)
- **Learn:** authN vs authZ · session vs token · JWT structure · the complete request flow · `PasswordEncoder` · roles vs authorities · `SecurityFilterChain` config · access + refresh tokens.
- **Don't learn yet:** full OAuth2 authorization-server setup, SAML, OIDC discovery, mTLS.
- **Practice:** **draw the request flow from memory**, three times, on paper.
- **Project connection:** trace your own app's actual filter chain.
- **Mock:** Round 4.

### Phase 7 — Microservices (file 08 Part A)
- **Learn:** monolith vs microservices trade-offs · communication (REST/Feign/async) · discovery · gateway · circuit breaker/retry/timeout · Saga (definition) · config · tracing.
- **Don't learn yet:** service mesh, K8s operators, event sourcing, CQRS implementation, distributed consensus.
- **Practice:** draw your system's architecture. Then answer "what happens when service B is down" out loud.
- **Project connection:** one real story about a downstream failure.
- **Mock:** Round 5.

### Phase 8 — Kafka + Redis (file 08 Parts B & C) — **conditional**
- **Only if on your resume or in the JD.** Otherwise skip and give the time to Phases 5 and 10.
- **Learn:** the 12 Kafka concepts table · the 3 likely questions · Redis: why cache, cache-aside, TTL, invalidation, `@Cacheable`/`@CacheEvict`.
- **Don't learn:** Kafka Streams, exactly-once internals, KRaft, Redis Cluster internals, Lua scripting.
- **Mock:** Round 5.

### Phase 9 — DSA (file 09)
- **Learn:** the 8 patterns. ~60 problems total.
- **Don't learn yet:** DP beyond Fibonacci, graphs (unless product-company target), tries, backtracking, segment trees.
- **Practice:** narrate every solution out loud with complexity, unprompted.
- **Mock:** Round 6.

### Phase 10 — Project + Scenarios (file 10)
- **Learn:** your Project Brief · the 13 project questions · the 8 scenarios.
- **Practice:** record yourself answering "explain your project" and listen back. It will be worse than you think the first time — that's the point of doing it early.
- **Mock:** Rounds 7, 8, 9.

---

# PART C — The 30-Day Plan

**Assumptions:** you're working full-time. Budget **2–2.5 hours on weekdays** and **4–5 hours on weekend days**. That's roughly 75 hours total — enough, if it's focused.

**Daily shape (weekday, ~2.5h):**
| Block | Time | What |
|---|---|---|
| Concepts | 60 min | Read + take notes in your own words |
| Speak | 20 min | Say the day's key answers **out loud**, timed to 60s |
| Code | 40 min | 2 DSA problems or a hands-on exercise |
| Revise | 20 min | Yesterday's + a spaced item from 7 days ago |

**Non-negotiable rule:** the "speak out loud" block is not optional. Reading builds recognition; speaking builds recall. Interviews test recall.

---

## Week 1 — Core Java + Java 8 (the foundation)

| Day | Topic | Interview questions | Coding | Project prep |
|---|---|---|---|---|
| **1** | OOP applied; interface vs abstract class; polymorphism | Top-100 #2, #9 | Two Sum; find duplicates | Start your Project Brief |
| **2** | String, StringBuilder, String pool; immutability | #16, #48 | First repeating char; palindrome | Fill in the stack section |
| **3** | `equals`/`hashCode`; `static`; `final`; method hiding | #10, #34, #35 | Second largest; third largest | Fill in scale numbers |
| **4** | Collections: List/Set/Map families, when to use which | #33, #57, #80 | Remove duplicates from sorted array | List what you personally built |
| **5** | **HashMap internals** (deep) + Hashtable + ConcurrentHashMap | #3, #20 | Character frequency (loop + stream) | — |
| **6** *(weekend)* | Exceptions; custom exceptions; try-with-resources. **+ Output questions O1–O20** | #12 | Balanced parentheses; missing numbers | Draft "explain your project" and **record it** |
| **7** *(weekend)* | JVM memory + GC. **Week 1 revision + self-test** | #36, #37, #85 | Re-solve 3 you got wrong | Re-record; compare |

## Week 2 — Java 8 + Spring/Spring Boot

| Day | Topic | Interview questions | Coding | Project prep |
|---|---|---|---|---|
| **8** | Lambdas; the 4 functional interfaces; method references | #27, #28, #29 | — | — |
| **9** | Streams: pipeline, lazy, intermediate vs terminal, `map`/`flatMap` | #5, #26 | Stream problems Q1–Q3 (file 03) | — |
| **10** | `groupingBy` + downstream collectors; `reduce`; `Optional` | #58, #41, #88 | Stream problems Q4–Q7 | Find a stream-able loop in your code |
| **11** | IoC/DI; constructor injection; stereotypes; scopes | #22, #30, #42 | Nth from end of linked list | Name every starter in your pom |
| **12** | `@SpringBootApplication`; **auto-configuration internals**; startup flow | #6, #7, #25 | Reverse a linked list | Run with `--debug`, read the report |
| **13** *(weekend)* | Bean lifecycle; AOP + proxy self-invocation; profiles; Actuator; logging | #43, #72, #69, #70, #71 | Sliding window: subarray with sum | — |
| **14** *(weekend)* | **Build a full CRUD API from an empty project in 30 min.** Week 2 revision | #23 review | Longest substring w/o repeating | Explain that API end-to-end, out loud |

## Week 3 — REST, Security, SQL, JPA

| Day | Topic | Interview questions | Coding | Project prep |
|---|---|---|---|---|
| **15** | REST principles; methods; **idempotency**; status codes | #14, #32 | Binary search + first occurrence | Write your error-response contract |
| **16** | DTOs; validation; `@RestControllerAdvice`; pagination; versioning | #13, #49, #50, #67, #68 | Kadane's | — |
| **17** | **Spring Security + JWT: draw the full flow 3×** | #15, #53 | — | Trace your app's real filter chain |
| **18** | SQL part 1: joins, GROUP BY/HAVING, execution order | #45, #81 | SQL Q1–Q6 (file 07) | — |
| **19** | SQL part 2: window functions, indexes, optimisation, normalization | #21, #46, #47, #82, #83 | SQL Q7–Q13 | — |
| **20** *(weekend)* | JPA: entity lifecycle, dirty checking, relationships, lazy/eager | #24, #64, #65 | Implement a queue with an array | **Turn on SQL logging; count queries per endpoint** |
| **21** *(weekend)* | **N+1** + `@Transactional` (propagation, isolation, the 3 traps) | #17, #18, #54, #55 | Re-solve 3 weak problems | Find a real N+1 → that's your bug story |

## Week 4 — Microservices, Concurrency, Scenarios, Mocks

| Day | Topic | Interview questions | Coding | Project prep |
|---|---|---|---|---|
| **22** | Microservices: monolith vs micro, communication, Feign, gateway, discovery | #19, #39, #60, #61 | — | **Draw your architecture from memory** |
| **23** | Resilience: circuit breaker, retry, timeout, fallback; Saga; tracing | #40, #62, #93 | Two-pointer + sliding window revision | One downstream-failure story |
| **24** | Concurrency: threads, pools, `synchronized`/`volatile`/Atomic, deadlock | #38, #56, #75, #77 | Fibonacci (3 ways) | — |
| **25** | Kafka + Redis **(only if on your resume)**; else double Day 21 & 26 | #84, #95 | Kth largest (heap) | — |
| **26** | **Scenarios 1–4** (slow API, connection pool, service down, duplicates) | #23, #51 | — | Map each to something in your project |
| **27** *(weekend)* | **Scenarios 5–8** (403, slow query, memory leak, concurrent update) + Java 17 | #44, #86, #87, #97 | Mixed timed set (5 problems, 20 min each) | Difficult bug + production issue stories |
| **28** *(weekend)* | **Full mock: Rounds 1, 2, 3** (file 13). Score yourself, list gaps | — | — | — |
| **29** | **Fix the gaps from Day 28.** Re-answer everything you fumbled | your weak list | — | — |
| **30** | **Full mock: Rounds 4–9.** Final revision of the Top 25 only | Tier 1 | — | Final "explain your project" recording |

---

## If you have less than 30 days

| Time available | Do exactly this |
|---|---|
| **14 days** | Top-25 questions + file 10 in full (project + scenarios) + files 02 §§1–7 and 03 Parts 1–3 + SQL Q1–Q7 + 25 DSA problems. Skip concurrency depth, Kafka, Java 17 |
| **7 days** | Top-25 only, spoken out loud until fluent. Your project brief and one API end-to-end. The 3 highest-value scenarios (slow API, connection pool, concurrent update). 10 DSA problems |
| **2 days** | "Explain your project" + one API end-to-end + Top-10 questions. That's it. Depth on ten things beats recognition of a hundred |

---

## Three rules that matter more than the schedule

1. **Speak everything.** The gap between "I know this" and "I can say this in 45 seconds under pressure" is the entire interview. Most candidates only discover it live.
2. **Depth on 25 beats breadth on 200.** Every 2026 source says the same thing, and my report data confirms it — interviewers ladder down until you stop. What matters is how far you can go on the questions they *actually* ask, which are highly predictable.
3. **Your project is the highest-leverage prep there is.** It's guaranteed to be asked, it's fully within your control, and it's where you can be genuinely better than every other candidate — because most people prepare for the technical questions and improvise the project round.
