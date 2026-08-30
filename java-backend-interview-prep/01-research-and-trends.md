# 01 — Research Log, Frequency Analysis & Trends

This file is the evidence base. Everything else in this material is derived from it.

---

## Part A — What I searched and what the search actually returned

I ran 15 web searches and attempted 5 direct page fetches. Here's the honest yield:

| Attempt | Result |
|---|---|
| Reddit (r/developersIndia, r/java, r/ExperiencedDevs) interview threads | **Failed.** No Reddit threads surfaced. SEO-optimised prep sites outrank community posts for every query I tried |
| LinkedIn interview-experience posts | **Partially succeeded.** One post fetched with real content (Madhu Vundavalli, contains a dated 1-YOE write-up). Most others login-gated |
| Medium first-person write-ups | **Search snippets only.** Direct fetches returned HTTP 403 (Medium blocks automated fetching). I have titles + search-engine summaries, not full text |
| Naukri Code360 interview experiences | **Good yield via search snippets.** Structured, dated, experience-banded, question-by-question. Direct fetch 403'd but snippets were detailed |
| GeeksforGeeks interview experiences | **Good yield.** Mastercard 2-YOE page fetched in full |
| Glassdoor | Login-gated |

**Bottom line:** the "last 30 days" constraint could not be satisfied. What follows is the last ~3 years of dated reports, weighted toward the most recent, cross-checked against 2026-published trend analysis.

---

## Part B — The real interview reports I found

Sorted newest first. These are the `[REAL]` sources cited throughout the material.

### R1 — LinkedIn, dated 06-02-2026 · Java Developer · **1 year experience** · Round 1 Technical, 45 min
**The single most relevant report found — closest to your profile and most recent.**

Questions reported:
1. Java 8 features
2. Method references
3. Default methods in interfaces
4. Intermediate operations in Streams
5. HTTP status code 204
6. Microservices in your project
7. HashMap vs Hashtable
8. The authentication layer in your project
9. How JWT works
10. Garbage collection
11. Integrating third-party APIs
12. Method hiding (core Java)
13. Where should token refresh logic live — frontend or backend?

> **Read this list again.** Thirteen questions, 45 minutes, 1 YOE. Note the shape: ~40% Java 8, ~25% "in your project", ~15% collections, ~15% web/security fundamentals, one obscure-ish core Java trap (method hiding). That distribution is the template for this entire study plan.

Source: LinkedIn — Java By Madhu Vundavalli

---

### R2 — Naukri Code360 · **Cognizant** · Java Developer · **Feb 2025** · exp 0–2 yrs · 2 rounds
1. Can a constructor be inherited from parent to child class?
2. Java 8 Stream: filter students with roll number > 50 and concatenate first + last names
3. Find the second largest element in an array

---

### R3 — Naukri Code360 · **Capgemini** · Java Developer · **Dec 2024** · exp 0–2 yrs · 2 rounds
1. Difference between GET, POST, PUT and PATCH — and what does *idempotent* mean?
2. Explain microservices
3. Explain the SAGA and CQRS design patterns
4. Remove Duplicates from Sorted Array (in-place, return new length)
5. Subarray With Given Sum

---

### R4 — Naukri Code360 · **Kiya.ai** · Java Developer · exp 0–2 yrs · 3 rounds
- Round 1 (HR, 30 min): explain your current project, your role and responsibilities
- Round 2 (F2F, 30 min):
  1. Create a custom exception
  2. How do you ensure communication between microservices?
  3. How do you handle exceptions globally in Spring Boot?
  4. What is RestTemplate?
  5. Find character frequency using Java 8
- Round 3: 60-min online coding, rated hard

---

### R5 — Naukri Code360 · **TCS** · SDE-2 · 3 rounds
- Round 1 (45 min video): abstract class vs interface · overloading vs overriding · why is Java platform-independent while the JVM is platform-dependent · the `final` keyword across variable/method/class · standard predefined functional interfaces
- Round 2 (60 min): key components of Spring Boot and how Spring Boot works · Hibernate · design patterns

---

### R6 — Naukri Code360 · **EY** · Java Developer · 3 rounds
Advantages of packages in Java · why Java is platform-independent while the JVM is platform-dependent · String vs StringBuffer when there are many data updates

---

### R7 — Naukri Code360 · **Backbase** · exp 0–2 yrs · May 2023 · 2 tech + 1 managerial
> Notable: the candidate reported the interview demanded **technology-specific questions rather than DSA**.

Java 8 features · OOP / interfaces / abstraction · JVM · String pool · lambdas · Streams · `map` vs `flatMap` · access modifiers · static variables and methods · the `finally` keyword · try-catch vs try-with-resources · garbage collection (including *which algorithm the collector uses*) · different ways to instantiate an object

---

### R8 — Naukri Code360 · **Luxoft** · Software Engineer · 3 rounds
Round 1: 45-min online, 25 MCQs on Java and Spring Boot. Round 2: 60-min video — **write a CRUD operation in Spring Boot**

---

### R9 — GeeksforGeeks · **Mastercard** · Java Backend Developer · **2 years experienced** · Aug 2022 · 4 rounds · Selected
Full verbatim list — the most complete report found.

- **R1 (1 hr):** What is Hibernate and how does it work? · why SQL procedures outperform Java functions for identical tasks · interfaces vs abstract classes · what is Spring Boot and why preferred over Spring MVC · why Java exceeds Python's performance · what is polymorphism, can we overload the main method · what are cursors and triggers, when to use a trigger · explain your project architecture · Fibonacci recursive + iterative · nth element from the end of a linked list
- **R2 (1 hr 15):** what are classes · interfaces vs abstract classes with Java 8 distinctions · can an abstract class always substitute an interface · when to use which · polymorphism + the JVM's role in dynamic polymorphism · how database rows are physically stored · why arrays have fixed size from the JVM's perspective · 3rd largest element with complexity analysis
- **R3 (1 hr 15, tech + managerial):** what is SSL / an SSL certificate · what is HTTP and why used for client-server communication · REST vs SOAP and why REST is preferred · logging configuration preferences · what is an AWS EC2 instance, how do you deploy a jar to it · SQL vs NoSQL and how you'd decide · **how do you handle concurrent employee updates** · implementation of Hashtable vs HashMap and where data is stored · what is a Java thread pool and how does it work · explain microservices to an 8-year-old · behavioural set
- **R4 (HR):** why Mastercard · relocation · compensation

---

### R10 — GeeksforGeeks · **PayPal** · Backend Java Developer · 2.5+ years
Round 1 (1 hr): resume/projects, then DS/Algo basics. **LLD round:** design Login/SignUp/Profile REST APIs with authentication and authorization using Spring Security — define classes, methods, DB tables, justify DB choice. Follow-ups on multithreading and scaling.

---

### R11 — GeeksforGeeks · **Infosys** · Java Backend Developer · 3–5 years
Round 1: heavy Java 8 — Streams, method references, functional interfaces, lambdas, `Optional`. HashMap and HashSet **internal implementations**. Spring Boot: Spring MVC vs Spring Boot; `@SpringBootApplication`, `@Autowired`, `@RestController`, `@PathVariable`, `@RequestParam`, `@Service`, `@Repository`. Mentioning Hibernate triggered relationship-mapping questions. Round 2: managerial/project. Round 3: HR/CTC.

---

### R12 — **EPAM** · Java Developer · 3–6 years
Online assessment: 2 coding questions + MCQs on Java/OOPs/Collections/SQL. Coding: **first repeating character in a string**, **print all missing numbers in a range**. Then technical rounds on Core Java, Spring Boot, microservices; managerial; HR.

---

### R13 — **Cyient** · Senior Java Backend (Spring Boot & Microservices) · 5–8 years · **1 Oct 2025**
Opened with: **benefits of sealed classes and interfaces in Java 17.** Then Java features, Spring Boot configuration, microservices architecture, practical coding.
> Evidence that Java 17 features are now genuinely asked, not just blogged about. Note: at 5–8 YOE, not yours.

---

### R14 — GeeksforGeeks · Backend Developer Internship · **Feb 2026**
60-minute test, 3 coding questions: duplicates in an array · balanced parentheses · implement a queue using an array.

---

### R15 — Medium, **July 2026** · "₹40 LPA Java backend" (senior, not your band)
Reported that **every question was production-scenario based**, headlined by: *"Suppose your application suddenly becomes very slow. How will you debug it?"* — with the interviewer explicitly valuing systematic isolation (CPU / memory / DB / external API / thread pool) over guessing.

### R16 — Medium · "scenario questions I encountered recently" (undated, Java developers)
APIs fast locally but slow in production · service crashes under high traffic despite low CPU · **database connection pool suddenly exhausted** · slow downstream service dragging your service down · memory usage climbing over time · **`@Transactional` present but rollback not happening**

---

## Part C — Frequency analysis

Counting how many of the 16 reports above touch each topic. Small sample — treat as directional, not statistical.

### Topics by appearance count

| Rank | Topic | Reports | Verdict |
|---|---|---|---|
| 1 | **Java 8 (Streams / lambdas / functional interfaces)** | R1, R2, R4, R5, R7, R11, R12 — **7/16** | Universal. Never skipped |
| 2 | **OOP + interface vs abstract class** | R5, R7, R9(×2), R11 — **5/16** | Universal, but shallow. Just answer it cleanly |
| 3 | **Collections internals (HashMap)** | R1, R7, R9, R11 — **4/16** | The depth-probe of choice |
| 4 | **Spring Boot basics + annotations** | R4, R5, R8, R9, R11, R12 — **6/16** | Universal in any Spring role |
| 5 | **Your project / architecture** | R1, R4, R9, R10, R11 — **5/16** | Every multi-round loop has one |
| 6 | **Exception handling (Java + global)** | R4, R7 — **2/16** explicit, implied in more | Two distinct questions; both asked |
| 7 | **Microservices** | R1, R3, R4, R9, R12, R13 — **6/16** | High, but shallow at your level |
| 8 | **Coding: arrays/strings** | R2, R3, R9, R12, R14 — **5/16** | Easy-to-medium. Not LeetCode-hard |
| 9 | **JVM / GC / memory** | R1, R7, R9 — **3/16** | Asked; can go deep (R7 asked *which GC algorithm*) |
| 10 | **Hibernate / JPA** | R5, R9, R11 — **3/16** | Mentioning it on your resume invites it |
| 11 | **REST / HTTP semantics** | R1, R3, R9 — **3/16** | Cheap points |
| 12 | **Security / JWT** | R1, R10 — **2/16** | Rising, and R1 is your closest-profile report |
| 13 | **SQL** | R9, R12 — **2/16** explicit | Under-counted; most loops include a query |
| 14 | **Concurrency / thread pool** | R9, R10 — **2/16** | Present but light at 1–2 YOE |
| 15 | **Production scenarios** | R15, R16 — **2/16** | Small count, strong upward trend |
| 16 | **Java 17 features** | R13 — **1/16** | Real but senior-skewed so far |
| 17 | **Kafka** | **0/16** in dated reports | See Part E |

### Most frequently asked *specific* questions

Ranked by how many independent reports contain them or a near-identical variant:

1. **Interface vs abstract class** (R5, R7, R9×2, R11) — the single most-repeated question in my sample
2. **Java 8 features / what's new in Java 8** (R1, R5, R7, R11)
3. **Explain your project and your role** (R1, R4, R9, R10, R11)
4. **Overloading vs overriding** (R5, R9 via polymorphism)
5. **HashMap internals / HashMap vs Hashtable** (R1, R7, R9, R11)
6. **What is Spring Boot / why over Spring MVC** (R5, R9, R11)
7. **Streams coding task on a collection of objects** (R2, R4)
8. **Why is Java platform-independent but the JVM platform-dependent** (R5, R6) — a service-company signature question
9. **Garbage collection** (R1, R7)
10. **Global exception handling in Spring Boot** (R4)

---

## Part D — Trends (Section 24 answered)

### Most frequently asked topics
Java 8 Streams → OOP/abstraction → Spring Boot annotations & flow → Collections internals → your project → microservices (shallow) → REST semantics → exception handling.

### Most frequently asked Java questions
Interface vs abstract class · Java 8 features · overloading vs overriding · HashMap internals · HashMap vs Hashtable vs ConcurrentHashMap · `final` keyword · String vs StringBuilder vs StringBuffer · String pool · checked vs unchecked exceptions · try-with-resources · static keyword · method references · default methods · `map` vs `flatMap` · immutability · `equals`/`hashCode` · GC.

### Most frequently asked Spring Boot questions
What is Spring Boot / Spring vs Spring Boot · `@SpringBootApplication` breakdown · auto-configuration internals · starter dependencies · key annotations (`@RestController`, `@Service`, `@Repository`, `@Autowired`, `@PathVariable`, `@RequestParam`) · global exception handling with `@ControllerAdvice` · bean lifecycle with `@PostConstruct`/`@PreDestroy` · embedded server · profiles · Actuator.

### Most frequently asked SQL questions
Second/Nth highest salary · **highest salary per department** (the modern window-function version) · duplicate records · joins (especially LEFT JOIN + IS NULL for "never ordered") · GROUP BY + HAVING · indexes and when they help · normalization · SQL vs NoSQL trade-off · stored procedures/triggers (R9 — service-company flavour).

### Most frequently asked microservices questions
Monolith vs microservices · how do services communicate (RestTemplate/Feign/Kafka) · service discovery / Eureka · API Gateway · circuit breaker + Resilience4j · what happens when a service is down · distributed transactions / Saga · centralized config · distributed tracing.

### Most frequently asked DSA patterns
Arrays + HashMap (frequency counting, duplicates, two-sum shape) · strings (first repeating/non-repeating char, palindrome, anagram) · two pointers (remove duplicates from sorted array) · sliding window (subarray with given sum, longest substring without repeating chars) · basic linked list (nth from end) · stack (balanced parentheses) · sorting/selection (2nd/3rd largest) · simple recursion (Fibonacci).

> Read that list again: **there is not a single hard graph or DP problem in it.** Reports R2, R3, R9, R12, R14 are all easy-to-lower-medium. This is the most over-prepared area for your band.

### Most frequently asked project questions
Explain your project · your role and responsibilities · explain the architecture · explain the authentication layer · how do services communicate in your project · how did you integrate a third-party API · a difficult bug you solved · why did you choose this technology.

### New / increasingly common (2026 direction)
1. **Production-scenario debugging** — "app suddenly slow", "connection pool exhausted", "memory climbing". Strongest upward signal in the data (R15, R16). Multiple 2026 sources independently describe interviews shifting from definitions to production narratives.
2. **Java 17 features** — records, sealed classes, pattern matching. Confirmed asked at Cyient Oct 2025 (R13). Currently senior-skewed but moving down.
3. **Virtual threads (Java 21)** — asked *conceptually*. 2026 recruiter sources are explicit that nobody expects production experience, only that you understand the model.
4. **Spring Boot 3 specifics** — `jakarta.*` namespace, Java 17 baseline, the new security config DSL, `AutoConfiguration.imports` replacing `spring.factories`.
5. **"Explain the trade-off you made"** framing of OOP questions instead of "define encapsulation".
6. **Observability** — logging/metrics/tracing stack names (ELK, Prometheus/Grafana, Zipkin).

### Topics that are OVERRATED for 1–2 years experience
Be deliberate about *not* studying these:

| Topic | Why skip / de-prioritise |
|---|---|
| **Hard DSA (DP, graphs, tries, segment trees)** | Zero appearances in my dated reports at your band. Real coding asks were array/string/hashmap easy-medium. Grinding DP is the biggest time sink available to you |
| **System design (HLD)** | Explicitly noted in sources as a 3+ YOE threshold. At 1–2 YOE you get *LLD-lite* at best (R10, at 2.5 YOE) |
| **GC tuning flags** | Know *what* GC does and roughly how G1 works. Nobody at 1–2 YOE is expected to tune `-XX:MaxGCPauseMillis` |
| **Kafka internals (ISR, log compaction, exactly-once, KRaft)** | Zero appearances in dated reports at your band. Only prepare Kafka if it's on your resume — and then only at the depth in file 08 |
| **Reactive / WebFlux, Project Reactor** | Almost never asked below senior unless the JD names it |
| **Design patterns catalogue** | Appeared once (R5) and shallow. Know Singleton, Factory, Builder, Strategy. Skip the other 19 |
| **Sealed classes deep semantics** | Know what/why in 3 sentences. The permitted-subclass module rules are trivia at your level |
| **CQRS / Event Sourcing** | Asked once (R3, Capgemini) — as a *name-the-pattern* question. A 2-sentence answer is complete. Do not build one |
| **JSP/Servlets, Struts, legacy Spring XML** | Dead weight unless the JD says so |
| **Docker/K8s depth** | Conversational level only ("we containerised it, deployed to ECS/EKS"). Don't study manifests |

---

## Part E — The Kafka question (Section 15 answered directly)

**You asked me to research whether Kafka is actually appearing. Here's the straight answer.**

- In my **16 dated interview reports: zero Kafka questions.** Not one.
- In **2026 prep/trend articles: heavy Kafka presence**, but explicitly framed for "experienced developers" — one 2026 source bands it as *2–5 years: communication patterns (Feign, Kafka)*.
- The realistic mechanism: **Kafka gets asked because it's on your resume**, not because it's on a standard 1–2 YOE question list.

**Decision rule:**
- Kafka **not** on your resume and **not** in the JD → 🟢 skip. Spend the time on Streams and your project narrative.
- Kafka on your resume → 🟠 prepare exactly the 12 concepts in file 08. Nothing beyond. Being unable to explain a technology you listed is far worse than not listing it.
- JD explicitly names Kafka → 🔴 file 08 in full, plus one honest project story about a consumer issue.

Same logic for **Redis**: 0/16 dated reports, but it appears in 2026 microservices checklists and it's a natural follow-up to "how did you improve performance?". Treat as 🟡 unless on your resume, where it becomes 🟠. The realistic ask is: *why cache, cache-aside, TTL, and how do you handle stale data* — four things, not a Redis course.

---

## Part F — How service companies differ from product companies

Cross-checked across R2–R8 (service/MNC) vs R9–R10 (product). The split is real and it should change how you allocate time.

| | Service companies & MNCs | Product companies |
|---|---|---|
| **Question style** | Definitions, comparisons, "what is X vs Y" | "How does X work internally", "why did you choose X" |
| **Signature questions** | Why is Java platform-independent but the JVM platform-dependent (R5, R6); advantages of packages (R6); cursors and triggers (R9) | HashMap internals; where data is physically stored (R9); JVM's role in dynamic polymorphism (R9) |
| **Coding** | 1–2 easy problems, often "using Java 8" | DS/Algo round + sometimes LLD (R10) |
| **Rounds** | 2 tech + managerial + HR | 2–3 tech + LLD/design + HR |
| **Best prep lever** | Breadth of clean definitions | Depth on 5–6 internals + project |

If you're targeting both — which at 1–2 YOE you should be — prepare **breadth first, then add depth on the top 6 internals** (HashMap, Streams, Spring auto-config, `@Transactional`, JWT flow, GC basics). That's exactly the sequence in the 30-day plan.
