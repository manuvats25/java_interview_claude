# 14 — Final Executive Summary

The condensed version. If you print one file, print this one.

---

## If you have only 30 days — the 10 highest-ROI topics

| # | Topic | Why it earns the slot |
|---|---|---|
| 1 | **Collections internals, HashMap above all** | The universal depth-probe. Appears in R1, R7, R9, R11. Interviewers ladder five follow-ups deep on it |
| 2 | **Java 8 Streams + functional interfaces** | 7 of 16 reports. The only topic asked in *every* era of my sample, and usually as live coding |
| 3 | **Spring Boot: `@SpringBootApplication` → auto-configuration → startup** | The Spring opener, and the question that separates "I use it" from "I understand it" |
| 4 | **Your own project, end to end** | Guaranteed to be asked. Fully in your control. Where most candidates are weakest |
| 5 | **JPA/Hibernate: lazy loading + N+1** | The most-cited Hibernate interview question in 2026 sources; also your best "real experience" signal |
| 6 | **REST: methods, status codes, idempotency** | Asked verbatim in R1 and R3. Cheapest points available |
| 7 | **Exception handling — Java + `@ControllerAdvice`** | Two questions in one; both appear in real reports (R4, R7) |
| 8 | **SQL: joins, GROUP BY/HAVING, Nth highest, top-N-per-group** | Nearly every loop has a written query |
| 9 | **JWT authentication flow end to end** | Three of R1's thirteen questions. Rising fast |
| 10 | **Production scenario debugging** | Strongest upward trend in the 2026 data (R15, R16) |

---

## Top 20 Java Questions

1. Interface vs abstract class (incl. what Java 8 changed) `[REAL]`
2. How does HashMap work internally? `[REAL]`
3. What happens on a collision, and what changed in Java 8? `[REAL]`
4. HashMap vs Hashtable vs ConcurrentHashMap `[REAL]`
5. `equals()` / `hashCode()` contract — and what breaks without it
6. What are the Java 8 features? `[REAL]`
7. Intermediate vs terminal stream operations; what "lazy" means `[REAL]`
8. `map` vs `flatMap` `[REAL]`
9. Functional interfaces — Predicate, Function, Consumer, Supplier `[REAL]`
10. Method references — the four kinds `[REAL]`
11. String vs StringBuilder vs StringBuffer `[REAL]`
12. The String pool; what `new String("x")` creates `[REAL]`
13. Overloading vs overriding + the JVM's role in dynamic dispatch `[REAL]`
14. Can you override a static method? (method **hiding**) `[REAL]`
15. Checked vs unchecked exceptions; which you throw and why `[REAL]`
16. try-catch vs try-with-resources; suppressed exceptions `[REAL]`
17. `final` — variable, method, class `[REAL]`
18. Garbage collection — how it works, which collector, why you can't force it `[REAL]`
19. JVM memory: heap, stack, metaspace; heap vs stack `[REAL]`
20. `Optional` — and `orElse` vs `orElseGet` `[REAL]`

**Runners-up:** immutability + build an immutable class · ArrayList vs LinkedList · Comparable vs Comparator · `static` keyword · Integer cache · fail-fast iterators · generics/type erasure · why Java is platform-independent but the JVM isn't `[REAL]`.

---

## Top 20 Spring Boot Questions

1. What is `@SpringBootApplication` — what does each part do? `[REAL]`
2. What happens when a Spring Boot application starts? `[REAL]`
3. How does auto-configuration work internally? Where does the list come from?
4. How do your own beans override an auto-configuration? (`@ConditionalOnMissingBean`)
5. A bean isn't created — how do you debug it? (`--debug` → Condition Evaluation Report)
6. Spring vs Spring Boot `[REAL]`
7. Spring MVC vs Spring Boot — are they alternatives? `[REAL]`
8. Explain IoC and DI
9. Why constructor injection over field injection?
10. What happens when two beans implement the same interface? (`@Primary` / `@Qualifier`)
11. `@Component` vs `@Service` vs `@Repository` — real differences `[REAL]`
12. Bean scopes — and why a singleton service must be stateless
13. Bean lifecycle; `@PostConstruct` / `@PreDestroy`
14. What is AOP, and how does Spring implement it? `[REAL]`
15. Why does `@Transactional` silently fail on self-invocation?
16. `@Bean` vs `@Component` — when do you need `@Bean`?
17. How do you handle exceptions globally? (`@RestControllerAdvice`) `[REAL]`
18. Profiles and externalised configuration; property precedence
19. Embedded server — how does it work, how do you swap it?
20. Actuator — which endpoints, and how do you secure them? `[REAL]` (logging variant)

---

## Top 15 SQL / JPA Questions

1. Second highest salary — and what if there are ties? `[REAL]`
2. Highest-paid employee **per department** (top-N-per-group)
3. Find and delete duplicate records
4. Customers who never placed an order (anti-join; `NOT IN` vs `NOT EXISTS`)
5. Count per department **including empty ones** (`COUNT(e.id)` not `COUNT(*)`)
6. INNER vs LEFT vs RIGHT join — and the LEFT-JOIN-`WHERE` trap
7. `WHERE` vs `HAVING`; SQL execution order
8. How do indexes work, and when are they *not* used?
9. How would you optimise a slow query? `[REAL]`
10. What is Hibernate and how does it work? `[REAL]`
11. Entity states, persistence context, dirty checking
12. `@OneToMany` / `@ManyToOne`; owning vs inverse side `[REAL]`
13. Lazy vs eager; `LazyInitializationException` and the *right* fix
14. The N+1 problem — detect and fix
15. `@Transactional` — propagation, isolation, and the three traps

**Runners-up:** `PreparedStatement` vs `Statement` + SQL injection · `save()` vs `saveAndFlush()` · JPQL vs native · dirty/non-repeatable/phantom reads · normalization · SQL vs NoSQL `[REAL]`.

---

## Top 15 Microservices Questions

1. Explain microservices; monolith vs microservices `[REAL]`
2. When would you *not* use microservices?
3. How do services communicate in your project? `[REAL]`
4. Sync vs async — how do you decide?
5. What is RestTemplate? Why Feign instead? `[REAL]`
6. What timeouts have you configured, and what happens without them?
7. How does one service find another? (Eureka / K8s DNS)
8. What does an API Gateway do, and why?
9. What is a circuit breaker? What are its three states?
10. **Service B is down — walk me through what happens in Service A**
11. Where do retry, timeout and circuit breaker sit relative to each other?
12. How do transactions work across services? What is Saga? `[REAL]`
13. What if your DB commits but the event publish fails? (outbox)
14. How do you debug a request spanning four services? (correlation ID, tracing)
15. What is CQRS? `[REAL]` — *two sentences, then stop*

---

## Top 10 Security Questions

1. Authentication vs authorization — and 401 vs 403
2. How does JWT work? What's inside a token? `[REAL]`
3. Is a JWT encrypted? What stops tampering? `[REAL]`
4. **Walk me through the complete flow: login → token → subsequent request → controller** `[REAL]`
5. Session vs token authentication — the real trade-off
6. How do you log a user out with a stateless token?
7. Access token vs refresh token — and where should refresh logic live? `[REAL]`
8. How are passwords stored? (hashed with BCrypt — **never** "encrypted")
9. Roles vs authorities; why `hasRole('ADMIN')` looks for `ROLE_ADMIN`
10. Why is CSRF disabled for a stateless API — and when would you keep it on?

---

## Top 10 DSA Patterns

| # | Pattern | Representative problems |
|---|---|---|
| 1 | **HashMap / HashSet** | Duplicates `[REAL]` · first repeating char `[REAL]` · frequency `[REAL]` · two sum |
| 2 | **Two pointers** | Remove duplicates from sorted array `[REAL]` · palindrome · pair with sum |
| 3 | **Single-pass array tracking** | Second largest `[REAL]` · third largest `[REAL]` · max/min |
| 4 | **Sliding window** | Subarray with given sum `[REAL]` · longest substring w/o repeats `[REAL]` · max sum size-k |
| 5 | **String manipulation** | Reverse · anagram · missing numbers `[REAL]` |
| 6 | **Stack** | Balanced parentheses `[REAL]` · min-stack · next greater element |
| 7 | **Linked list two-pointer** | Nth from end `[REAL]` · middle · cycle detection · reverse |
| 8 | **Recursion + memoisation** | Fibonacci three ways `[REAL]` · simple backtracking |
| 9 | **Binary search** | Classic · first/last occurrence · rotated array |
| 10 | **Heap / PriorityQueue** | Kth largest · top-K frequent |

**Skip for your band:** dynamic programming beyond Fibonacci, graphs, tries, backtracking, segment trees. Zero appearances in my dated reports at 1–2 YOE.

---

## Top 10 Project Questions

1. Explain your project `[REAL]`
2. Explain the architecture — and draw it `[REAL]`
3. What exactly did **you** build? `[REAL]`
4. Walk me through one API end to end `[REAL]`
5. Explain the authentication layer in your project `[REAL]`
6. How do your services communicate? `[REAL]`
7. How did you integrate a third-party API? `[REAL]`
8. Tell me about the hardest bug you fixed
9. Have you optimised anything for performance? What were the numbers?
10. What would you improve if you could?

---

## What coverage can you realistically expect?

I'm going to answer this honestly rather than give you a comforting number.

**What the evidence supports:**

- The questions in my 16 dated reports repeat across companies, years and experience bands to a degree that genuinely surprised me. Interface vs abstract class appears in five separate reports spanning 2020 to 2026. Java 8 appears in seven. That repetition is the single strongest finding of this research, and it means **the question space at 1–2 YOE is small and predictable.**
- Master the 🔴 items and you will recognise the large majority of what a service company or MNC asks, because those interviews are built almost entirely from Core Java + Java 8 + Spring Boot annotations + a couple of SQL/coding questions.
- Mid-tier product companies: solid coverage on the Java/Spring rounds. The DSA round is the variable, and that's a function of your practice volume, not this document.
- Top-tier product companies: this covers the technical rounds, but their DSA and LLD bar needs dedicated practice beyond 30 days. Don't let this material give you false confidence there.

**What I will not claim:**

I'm not going to tell you "you'll cover 85% of questions." Any number like that would be invented — my sample is 16 reports, skewed toward Indian service companies, mostly 2022–early 2026, and biased toward candidates who were selected and chose to write it up. Coverage also depends entirely on the interviewer, the JD, and what's on your resume.

**The thing that actually decides outcomes at your level**, based on this evidence: it isn't coverage. Almost every candidate at 1–2 YOE can define polymorphism. The differentiators are:

1. **Can you go two levels deeper than the definition** when the interviewer pushes? (That's what the follow-up trees in file 11 are for.)
2. **Can you talk about your own project convincingly for twenty minutes**, with specifics and numbers? (Almost nobody prepares this, and it's guaranteed to be asked.)
3. **Do you say "I don't know" cleanly** instead of bluffing? Interviewers push until they find your edge — finding it gracefully costs one question; bluffing past it costs the round.

Prepare the Top 25 until you can *speak* them, own your project story completely, and be honest about your limits. That combination beats memorising 200 answers, and it's what this whole system is built to produce.

---

## Ready when you are

Say **"start mock round 1"** — or any round 1–9 from file 13 — and I'll interview you one question at a time, push follow-ups, and score you.
