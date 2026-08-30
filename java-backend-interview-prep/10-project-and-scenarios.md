# 10 — Project Questions & Production Scenarios

**This is the highest-ROI file in the whole set.**

Every multi-round report I found (R1, R4, R9, R10, R11) contained a project round. R4's *entire first round* was "explain your current project, your role and responsibilities." And it's the round most candidates wing — which means it's the cheapest place to beat other candidates.

Meanwhile production-scenario questions are the fastest-growing category in 2026 (R15, R16). Part B covers the eight you asked for.

---

# PART A — Project-Based Preparation

## Before anything else: build your Project Brief

Write these out **for your actual project** and rehearse until fluent. Everything in Part A depends on having this.

```
PROJECT BRIEF (fill this in and memorise it)
────────────────────────────────────────────
Domain / what it does:      ____________________
Who uses it, and scale:     ____ users, ____ req/day, ____ peak RPS, DB size ____
Architecture:               monolith / N microservices — name them
My services / modules:      ____________________
Stack:                      Java __, Spring Boot __, DB __, cache __, broker __, cloud __
Team size and my role:      ____________________
What I personally built:    3 specific things, with outcomes
Hardest bug I fixed:        ____________________
One thing I'd redo:         ____________________
Numbers I can quote:        latency before/after, query count, throughput, error rate
```

**Two rules that decide this round:**
1. **Never say "we".** Interviewers are listening for what *you* did. Use "the team did X, and I owned Y."
2. **Have numbers.** "It was faster" is worthless. "p95 dropped from 1.8s to 240ms" is memorable and invites a good follow-up.

If you genuinely don't know a number, say "I don't remember the exact figure, it was roughly X" — an estimate with a caveat beats a fabricated precision that collapses under one follow-up.

---

## Q1 — "Explain your project." 🔴 `[REAL]` R1, R4, R9, R10, R11

### Strong interview answer — the 90-second structure
> "It's a [domain] platform that lets [users] do [core action]. On the backend it's [N] Spring Boot services — [name 2-3] — behind an API gateway, with PostgreSQL for transactional data, Redis for caching, and Kafka for asynchronous events. It handles roughly [X] requests a day with a peak of about [Y] per second.
>
> I own the [specific service]. My main pieces of work were: building the [X] API end to end, adding [Y] which cut [metric] by [amount], and fixing [Z]. I work in a team of [N] — [N] backend, [N] frontend — on two-week sprints.
>
> Happy to go deeper on any part — the architecture, a specific API, or the trickiest problem we hit."

That last line is deliberate: it hands the interviewer an easy next question and signals confidence.

### Technical explanation — what they're actually assessing
Four things, in this order: (1) can you describe a system coherently; (2) do you understand parts you didn't personally write; (3) did you make real decisions or just tickets; (4) can you scope your answer — do you ramble for eight minutes or give a structured 90 seconds and offer to go deeper?

### Common mistakes
- Starting with the frontend or the login screen. Start with the **business purpose**, then architecture.
- Listing technologies without saying what they do *for you*. "We used Kafka" → "We used Kafka so order placement doesn't block on the notification service."
- Claiming ownership of things you can't explain. If they probe and you fold, everything else you said becomes suspect.
- Going 10 minutes without pausing. Aim for 90 seconds, then stop.

### Follow-ups you will get
- Why microservices and not a monolith? (→ file 08 §1, and be honest if the answer is "it was that way when I joined")
- Which part did you personally design?
- What would you change?
- How many users / how much data? ← **have this number**

---

## Q2 — "Explain the architecture." 🔴

### Strong interview answer
> "Client apps hit an API gateway, which handles TLS termination, JWT validation, rate limiting, and routing. Behind it are [N] services — order, payment, inventory, notification — each with its own database, so no service reads another's tables. Synchronous calls between them go over REST through Feign clients with a Resilience4j circuit breaker; anything that doesn't need an immediate answer goes over Kafka. Config comes from Spring Cloud Config so the same artifact runs in every environment. Logs go to ELK with a correlation ID injected at the gateway, and metrics to Prometheus and Grafana."

### **Draw it.** If there's a whiteboard or shared screen, use it:
```
   [Web / Mobile]
         │
   ┌─────▼──────────┐
   │  API Gateway   │  auth · rate limit · routing · correlation-id
   └─────┬──────────┘
         │
   ┌─────┴─────┬──────────────┬──────────────┐
   │           │              │              │
[Order svc] [Payment svc] [Inventory svc] [Notification svc]
   │           │              │              ▲
[orders DB] [payments DB] [inventory DB]     │
   │                                         │
   └──────────► Kafka (order.created) ───────┘
                    │
            [Redis]  [Config Server]  [Eureka]  [ELK / Prometheus]
```

### Follow-ups
- Why a gateway rather than calling services directly? (→ single entry point for cross-cutting concerns)
- What happens if the gateway goes down? (→ single point of failure; run multiple replicas behind a load balancer)
- How do services find each other? (→ Eureka, or K8s DNS)
- Why database-per-service? What if you need a join across two? (→ API composition, or a read model populated from events. **Not** a cross-database join)

---

## Q3 — "Explain one API end-to-end." 🔴 the most common deep-dive

Pick **one API you know completely** and rehearse it. Ideally a POST with validation, a DB write, and an external call.

### Strong interview answer — `POST /api/v1/orders`
> "Request comes in with a JWT. The gateway validates the signature and forwards it. In the order service, the JWT filter parses the token and populates the SecurityContext. It hits `OrderController.create`, which takes a `CreateOrderRequest` DTO — not the entity — annotated with `@Valid`, so bean validation runs first and a failure short-circuits to my `@RestControllerAdvice`, returning a 400 with field-level errors.
>
> The controller delegates to `OrderService.create`, which is `@Transactional`. It loads the customer, validates business rules that annotations can't express — credit limit, product availability — maps the DTO to an `Order` entity, and saves it through the repository. Hibernate generates the INSERT but doesn't flush until commit.
>
> Then it writes an `OrderCreated` row to an outbox table **in the same transaction**, so the event can't be lost if the commit succeeds but publishing fails. The transaction commits, a relay publishes the event to Kafka, and the inventory and notification services consume it independently.
>
> The controller returns 201 with a `Location` header and the created order DTO. Total latency is around 120 ms p95, mostly the database write."

### Technical explanation — what that answer demonstrates
Layering, DTO discipline, validation placement, transaction boundary, why the outbox exists, correct status codes, and awareness of latency. That's eight concepts inside one narrative — far more efficient than answering eight separate questions.

### Follow-ups
- Why `@Transactional` on the service and not the controller? (→ the service is the business-transaction boundary; controllers handle HTTP concerns and you don't want a transaction open across serialisation)
- What if Kafka is down when you publish? (→ that's exactly why the outbox exists — the relay retries)
- What if two requests create the same order? (→ Scenario 4 below — idempotency key)
- Why 201 and not 200? (→ file 06 §3)

---

## Q4 — "Explain your authentication flow." 🔴 `[REAL]` R1 asked verbatim

**Answer:** the full flow in file 06 Part B §4. Learn to *draw* it. Then add the project-specific layer:

> "In our system the access token lives 15 minutes and the refresh token 7 days, stored in Redis so we can revoke it. Roles come from a `user_roles` table and go into the token as a claim, and endpoints are protected both by URL rules and `@PreAuthorize` for ownership checks — a user can only fetch their own profile unless they have the ADMIN role. Between services we don't forward the user's token; each service authenticates with its own client-credentials token, so a compromised downstream service doesn't inherit the user's privileges."

**Follow-ups:** how do you log out with a stateless token · where does the client store the token · what if the token is stolen · what happens if the signing key changes · why JWT over sessions.

---

## Q5 — "Explain database interaction." 🔴

> "We use Spring Data JPA with Hibernate over PostgreSQL, with HikariCP for pooling. Repositories are interfaces extending `JpaRepository`; simple lookups use derived query methods, and anything with more than about three conditions moves to an explicit `@Query` in JPQL for readability. All to-one associations are `LAZY` and I fetch what a use case needs with a `JOIN FETCH` or an `@EntityGraph`, so we don't get N+1. For list endpoints I project directly into DTOs rather than loading entities, since we only need four columns. Schema changes go through Flyway migrations that are version-controlled and run at startup, so no one applies SQL by hand."

**Mentioning Flyway/Liquibase is a strong signal** — it says you've worked on a team with a real deployment process.

**Follow-ups:** how do you handle N+1 (→ file 07 §7) · lazy vs eager · how do you handle schema changes in production · what's your indexing strategy · have you ever had a slow query (→ Scenario 6).

---

## Q6 — "Explain your exception handling." 🔴

> "Three layers. Domain exceptions are unchecked and meaningful — `ResourceNotFoundException`, `InsufficientBalanceException` — thrown by the service layer. A `@RestControllerAdvice` translates each into the right status code and a consistent error body: timestamp, status, an application error code, a message, the path, and field errors for validation failures. And a catch-all handler for anything unexpected logs the full stack trace with a trace ID and returns a sanitised 500 quoting that trace ID, so support can find the exact log line without us ever leaking internals to the client."

**Follow-ups:** checked vs unchecked and which you throw · how do you handle exceptions in a filter (→ they bypass `@ControllerAdvice`! file 06 §6) · what do you log vs return · how do you handle a downstream service's error.

---

## Q7 — "Explain your logging." 🟠 `[REAL]` R9

→ file 05 §8. Add the project detail: *"Every request gets a correlation ID at the gateway, stored in the MDC by a filter so it appears on every log line and propagates in a header to downstream services. So when someone reports an error at 2:14 p.m., I search one trace ID and see the whole request across four services."*

---

## Q8 — "Explain a difficult bug you solved." 🔴

### The STAR-ish structure that works
**Situation** (1 sentence) → **Symptom** (what was observed, not what was wrong) → **Investigation** (the steps, including a dead end) → **Root cause** (the actual mechanism) → **Fix** (and why that fix and not another) → **Prevention** (what stopped it recurring).

### Worked example — adapt to your own experience
> "**Situation:** our order-search endpoint intermittently timed out, maybe 1 in 50 calls, only in production.
>
> **Symptom:** p99 latency was 8 seconds while p50 was 90 ms. No errors in the logs — just slow.
>
> **Investigation:** I ruled out the network by checking that the gateway saw the same latency. Then I enabled SQL logging in staging and replayed production-shaped traffic. The query count for one request varied from 3 to over 200 depending on how many results came back.
>
> **Root cause:** classic N+1. The search returned orders, and the DTO mapper touched `order.getItems()` on each one, which is a lazy collection. Small result sets were fine; large ones fired hundreds of queries. It only showed in production because staging data was tiny.
>
> **Fix:** replaced the finder with an `@EntityGraph` so items load in the same query. p99 went from 8 s to about 300 ms.
>
> **Prevention:** added a test asserting the query count for that endpoint stays under a threshold, so a regression fails the build. I also raised it in a team session, since the same pattern existed in two other services."

That answer works because it shows a **method**, admits the environment difference, and ends with prevention rather than just a fix.

### Common mistakes
- Picking a trivial bug (a typo, a null check).
- Describing a bug you didn't personally fix.
- Skipping the investigation. **The investigation is the part being assessed** — a candidate who says "I found it was N+1" without saying how looks like they were told.
- Blaming someone.

---

## Q9 — "Explain a production issue you handled." 🟠

Same structure, but emphasise **triage over root cause**:
> "First priority is restoring service, not understanding it — so we rolled back the deployment first, confirmed error rates dropped, and *then* investigated with the logs and heap dump we'd captured. The root cause was [X]. Afterwards we wrote it up and added an alert on [metric] so we'd catch it in minutes rather than hearing it from a customer."

Interviewers listen for: **mitigate → then diagnose**, awareness of blast radius, communication during the incident, and a follow-up action. If you've never handled a production incident, say so honestly and describe the closest thing — a staging outage, a bad data fix — rather than inventing one.

---

## Q10 — "Explain performance / database optimisation you did." 🔴

Have **one concrete story with numbers.** Pick from whichever is true for you:
- Added a missing index → query 2 s → 15 ms
- Fixed N+1 with a join fetch → 200 queries → 2
- Added Redis caching → p95 180 ms → 20 ms, DB load −90%
- Replaced offset pagination with keyset → last-page load 4 s → 60 ms
- Batched inserts with `hibernate.jdbc.batch_size` → 10k inserts from 40 s → 3 s
- Parallelised independent downstream calls with `CompletableFuture` → 600 ms → 250 ms

Frame it as: **measured → diagnosed → fixed → measured again.** The "measured again" is what makes it credible.

**Follow-up:** *"How did you know it was the database and not the application?"* → "The endpoint's latency scaled with result-set size, and the JVM was idle — low CPU, no GC pressure. That points at I/O, not compute. Enabling SQL logging confirmed the query count."

---

## Q11 — "Why did you choose technology X?" 🔴

**The honest answer is usually the best one:**
> "That predates me — it was chosen before I joined. What I can tell you is why it fits: [reason]. If I were choosing today for this workload I'd probably still pick it, because [reason]. The one thing I'd reconsider is [X], because [Y]."

That's far stronger than inventing a decision process. Interviewers can tell.

If you *did* choose: state the alternatives you considered, the criterion that decided it, and what you gave up. Every real decision has a cost — naming it is the credibility signal.

---

## Q12 — "What would you improve?" 🔴

Never say "nothing." Have three ready, ordered by honesty:
> "Three things. First, **test coverage** on the payment module is thin — around 40% — and it's the highest-risk code we have. Second, we have **no distributed tracing**; we have correlation IDs in logs but no span timings, so working out which hop is slow means reading logs across four services. Third, one service still does **synchronous calls in a loop** where a batch endpoint or an event would be much better — I've raised it, but it hasn't been prioritised against feature work."

This shows self-awareness, technical judgement, and realism about how engineering priorities actually work.

---

## Q13 — Quick answers for the remaining project questions

- **"Explain your role."** → "I'm a backend developer on a team of [N]. I own [service/module]. Day to day that's feature development in Spring Boot, code review, writing tests, and being on the rotation for production issues on our service. Recently I [specific thing]."
- **"Explain API integration."** `[REAL]` R1 asked about integrating third-party APIs → "We integrate [X]. I wrapped it in a client class so the vendor's model never leaks into our domain, configured connect and read timeouts, added a retry with backoff for transient 5xx, and a circuit breaker so their outage degrades our feature instead of taking us down. Their credentials come from environment config, never source. I also log the correlation ID both ways so we can trace a request into their support system."
- **"Explain microservice communication."** → file 08 §2, then your project's specific split of sync vs async.
- **"How do you test?"** → "Unit tests with JUnit 5 and Mockito for service logic, `@DataJpaTest` for repositories, `@WebMvcTest` with MockMvc for controllers, and a few integration tests with Testcontainers running a real PostgreSQL so we're not testing against H2 and getting different SQL behaviour." **Mentioning Testcontainers is a strong modern signal.**
- **"How do you deploy?"** → "Built with Maven in a GitHub Actions/Jenkins pipeline, packaged as a Docker image, pushed to a registry, deployed to [K8s/ECS]. Config is environment variables per environment, secrets from [vault/secrets manager]. Health checks come from the Actuator endpoints."

---

# PART B — Scenario-Based Questions

Format: **Problem → Investigation → Root cause candidates → Solution → Interview answer.**

The meta-lesson across every 2026 source: interviewers grade the **systematic approach**, not the answer. Saying "I'd check the code" reads as junior. Saying "first I'd isolate which layer" reads as someone who has actually been paged.

---

## Scenario 1 — "Your API suddenly takes 5 seconds instead of 200 ms." 🔴 `[REAL]` R15 (July 2026)

### Investigation — isolate the layer first
> "My first question is *what changed and when* — was there a deploy, a config change, a traffic increase, or a data-volume increase? And is it every endpoint or one? All endpoints slow points at a shared resource: the DB, the connection pool, GC, or the host. One endpoint slow points at that endpoint's own code or query.
>
> Then I isolate the layer in this order:
> 1. **Client vs server** — do server-side metrics show 5 s, or does only the client? If only the client, it's network, DNS, or TLS.
> 2. **App vs downstream** — check APM or timing logs. If the app spends 4.8 s waiting on a DB call or an HTTP call, the app isn't the problem.
> 3. **JVM health** — CPU, heap usage, GC pause time and frequency. A pattern of long full GCs means a memory problem, not a slow query.
> 4. **Thread state** — a thread dump. If most threads are BLOCKED on a lock or WAITING on the connection pool, that's the answer immediately.
> 5. **Database** — slow query log, `EXPLAIN` on the suspect query, check for lock waits and index usage."

### Root cause candidates, ranked by how often they're actually it
| Cause | Signal |
|---|---|
| Missing index / data growth crossed a threshold | One query slow; `EXPLAIN` shows a full scan; started gradually |
| N+1 introduced by a code change | Latency scales with result-set size; query count explodes |
| Connection pool exhaustion | Threads WAITING on `getConnection`; latency ≈ connection timeout |
| Slow downstream dependency | Time is spent in an HTTP call; their metrics are also degraded |
| GC pressure / memory leak | Long GC pauses, rising heap after each collection |
| Missing/failing cache | Cache hit ratio dropped; DB load spiked at the same moment |
| Lock contention | Threads BLOCKED on a monitor; CPU low but latency high |
| Traffic spike | Request rate up; everything queues |

### Interview Answer (the ~60-second version)
> "I'd resist guessing and isolate systematically. First: what changed, and is it one endpoint or all? Then I'd look at where the time actually goes — APM traces or timing logs to see whether it's in our code, the database, or a downstream call. In parallel I'd check JVM health, because long GC pauses look exactly like slow code, and take a thread dump, because threads blocked on a lock or waiting for a database connection tell you the answer instantly. Most often at this point it turns out to be the database — a query that lost its index as data grew, or an N+1 that a recent change introduced. Once I have the evidence I fix the specific cause and add a metric or alert so we catch it earlier next time. What I wouldn't do is start tuning thread pools or heap flags before I know which layer is slow."

---

## Scenario 2 — "The database connection pool is exhausted." 🔴 `[REAL]` R16

### The symptom
`HikariPool-1 - Connection is not available, request timed out after 30000ms`. Requests hang for exactly the connection timeout, then fail.

### Investigation
> "Pool exhaustion means every connection is checked out and threads are queueing. There are only three shapes of cause: connections are held **too long**, **leaked** entirely, or there simply **aren't enough** for the load. I'd check the pool metrics first — Hikari exposes active, idle, pending. If active is at max and idle is zero with a growing pending count, that's confirmed.
>
> Then: are queries slow? Check the slow query log and whether the DB shows lock waits. If the database is healthy and fast, connections are being held for non-DB work — or leaked."

### Root cause candidates
| Cause | Detail |
|---|---|
| **Slow queries** | The most common. A missing index turns a 10 ms query into 2 s, so each connection is held 200× longer and the pool drains at 1/200th the load |
| **Connection leak** | Not closed on an error path — a `try` without `finally`, or a manual `getConnection` outside Spring's management |
| **Long transactions** | `@Transactional` wrapping an HTTP call or file I/O; the connection is held for the whole external call |
| **`REQUIRES_NEW` in a loop** | Each iteration takes a *second* connection while holding the first |
| **Pool too small for real concurrency** | Genuine growth; the default `maximumPoolSize` is 10 |
| **Async/parallel work each taking a connection** | A parallel stream doing DB work multiplies connection demand invisibly |

### Solution
1. Enable `spring.datasource.hikari.leak-detection-threshold=30000` — it logs a **stack trace** of the code holding a connection too long. This finds leaks in minutes.
2. Fix slow queries (index, `EXPLAIN`).
3. Move external calls **outside** the transaction boundary.
4. Use try-with-resources / let Spring manage connections; never `getConnection()` manually.
5. Size the pool against what the DB can handle, **not** arbitrarily large.
6. Add alerting on pending-connection count.

### Interview Answer
> "Exhaustion means all connections are checked out and threads are queueing for one. There are really only three causes: held too long, leaked, or not enough of them. I'd start with the Hikari metrics to confirm, then check whether queries are slow — a missing index is the single most common cause, because it multiplies how long each connection is held. If the database is fast, then something is holding connections for non-database work, and the classic culprit is a `@Transactional` method that makes an HTTP call inside the transaction. For leaks I'd turn on Hikari's leak-detection threshold, which logs the stack trace of whoever is holding a connection too long. The thing I'd avoid is just raising the pool size — that usually pushes the bottleneck onto the database and turns a queue into a database overload."

---

## Scenario 3 — "One microservice is down. What happens?" 🔴

→ Full answer in **file 08 §5**. The arc: cascade risk → timeout → circuit breaker opens → fallback → graceful degradation vs honest failure → async alternative → alerting.

The sentence that matters most: *"Without a timeout, none of the rest of it works — a call that never returns can't be retried, circuit-broken, or failed over."*

---

## Scenario 4 — "An API is receiving duplicate requests." 🔴 `[REAL]` R16

### Why it happens
> "Almost always retries. The client timed out but the server actually succeeded; the client doesn't know that and retries. Or a user double-clicks, or a load balancer or gateway retries on a 5xx, or a message is redelivered because Kafka is at-least-once. In a distributed system duplicates aren't an edge case — they're guaranteed, so the design has to assume them."

### Solution — an idempotency key
```java
@PostMapping
public ResponseEntity<OrderDto> create(@RequestHeader("Idempotency-Key") String key,
                                       @Valid @RequestBody CreateOrderRequest req) {
    // Atomic claim: INSERT ... ON CONFLICT DO NOTHING, or a unique constraint on the key
    Optional<IdempotencyRecord> existing = idempotencyRepo.findByKey(key);
    if (existing.isPresent()) {
        return ResponseEntity.ok(existing.get().getStoredResponse());   // replay, don't re-execute
    }
    OrderDto created = orderService.create(req);
    idempotencyRepo.save(new IdempotencyRecord(key, created));           // TTL, e.g. 24h
    return ResponseEntity.created(...).body(created);
}
```

**The critical detail** — say this and you're ahead of most candidates:
> "The check and the insert have to be **atomic**, or two concurrent duplicates both pass the 'does it exist' check and both create an order. So I rely on a **unique constraint on the idempotency key** and catch the constraint violation, rather than a read-then-write. The database enforces it; my application code can't, because between my read and my write another request can slip in. That's a check-then-act race, and the database is the only place with a serialisation point."

### Other layers of defence
- **Natural idempotency** — design so repetition is harmless: `UPDATE ... SET status='PAID' WHERE id=? AND status='PENDING'` and check the affected row count.
- **Business-key uniqueness** — a unique index on `(customer_id, cart_id)` so the same cart can't produce two orders.
- **Client-side** — disable the button, debounce.
- **Kafka consumers** — dedupe on `eventId` before processing (file 08 Part B).

### Interview Answer
> "Duplicates usually come from retries — the client timed out but the server had already succeeded — or from at-least-once message delivery. The general fix is to make the operation idempotent. For a POST that isn't naturally idempotent, I'd require an `Idempotency-Key` header: the first request processes and stores the response against that key, and any repeat with the same key replays the stored response instead of executing again. The subtlety is that the check and the create must be atomic — I enforce it with a unique constraint on the key and handle the violation, because a read-then-write has a race window where two concurrent duplicates both get through."

---

## Scenario 5 — "The JWT is valid but the user still gets 403." 🔴 `[REAL]` R1-adjacent

**Key framing to open with:** *"403 means authentication succeeded — Spring knows who they are — and authorization failed. So the token isn't the problem; the authorities or the rule are. That immediately narrows it."*

### The checklist, in the order I'd actually check
1. **Role prefix mismatch** — the #1 cause. The token has `ADMIN` but the check is `hasRole('ADMIN')`, which looks for `ROLE_ADMIN`. Or the reverse: authorities stored as `ROLE_ADMIN` and the check is `hasAuthority('ADMIN')`. → file 06 §6.
2. **Authorities not populated in the filter** — the JWT filter authenticated the user but built the `UsernamePasswordAuthenticationToken` with an empty authorities list, so they're authenticated with *no* permissions.
3. **Wrong claim read** — roles are under a different claim name than the filter looks for, or nested (`realm_access.roles` in Keycloak).
4. **Rule ordering** — `anyRequest().authenticated()` placed *before* the specific `hasRole` rule, or an overly broad matcher catching the path first. First match wins.
5. **Method security not enabled** — `@PreAuthorize` silently does nothing without `@EnableMethodSecurity`. (Different symptom — that causes a 200, not a 403 — but worth checking the inverse.)
6. **`@PreAuthorize` expression is genuinely false** — an ownership check like `#id == authentication.principal.id` failing because the principal is a `String` username, not your user object, so the comparison never matches.
7. **CSRF** — for a non-GET request with CSRF enabled and no token, Spring returns 403. Very commonly misdiagnosed as an authorization bug.
8. **The SecurityContext was lost** — the work happens on a different thread (`@Async`, parallel stream, `CompletableFuture`), and `SecurityContextHolder` is a **ThreadLocal**, so the new thread has no authentication. → file 04 §10.
9. **A CORS preflight `OPTIONS`** being rejected — the browser reports it confusingly.

### How I'd debug it fast
> "Set `logging.level.org.springframework.security=DEBUG`. It logs which filter rejected the request and why, and prints the authorities on the `Authentication` object. That single setting usually turns a 30-minute guess into a 2-minute answer. I'd also decode the token at jwt.io to see the actual claims rather than assuming what's in it."

### Interview Answer
> "A 403 with a valid token means authentication worked and authorization failed, so I'd stop looking at the token's validity and look at authorities. In my experience the most common cause is the `ROLE_` prefix mismatch — `hasRole('ADMIN')` checks for `ROLE_ADMIN`, so if the token carries a plain `ADMIN` authority the check fails. Next I'd verify the filter is actually populating authorities on the Authentication object rather than an empty list, then check rule ordering in the security config, since the first matching rule wins. Two less obvious ones: CSRF returning 403 on a POST if it wasn't disabled for a stateless API, and the SecurityContext being unavailable because the work moved to another thread — it's a ThreadLocal. To narrow it down I'd turn on DEBUG logging for Spring Security, which tells you exactly which filter rejected the request."

---

## Scenario 6 — "A database query is slow. How do you optimise it?" 🔴 `[REAL]` R16

→ The full checklist is in **file 07 Part D**. The 60-second version:

> "First I'd get the actual execution plan with `EXPLAIN ANALYZE` rather than guessing — I want to see whether it's doing a sequential scan, what the join order is, and whether the row estimates are anywhere near reality, because a badly-off estimate usually means stale statistics. The most common finding is a missing index on a `WHERE` or `JOIN` column. The second most common is an index that exists but *can't be used* because the predicate wraps the column in a function, uses a leading wildcard, or compares mismatched types. After that: select only the columns you need so a covering index can serve it, rewrite correlated subqueries as joins or window functions, and check for a composite index whose column order doesn't match the query's leftmost prefix. If the query is genuinely optimal and still slow, then I'd look at caching or a read replica — but only after the query itself is right, because caching a bad query just hides it."

---

## Scenario 7 — "Your application has a memory leak. How do you investigate?" 🔴 `[REAL]` R16

### Confirm it's actually a leak
> "First distinguish a leak from normal pressure. A leak shows as heap that keeps climbing **after** full GCs — the post-GC baseline rises over hours or days until you get `OutOfMemoryError: Java heap space`. If the heap sawtooths back down to a stable baseline, it's high allocation rate, not a leak, and the fix is different."

### Investigation
1. **Monitor first** — heap used after GC over time, from Actuator/Micrometer metrics or GC logs. Establish the trend and the timescale.
2. **Capture a heap dump** — `jmap -dump:live,format=b,file=heap.hprof <pid>`, or better, run with `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps` so you get one automatically at the moment of failure. Take **two** dumps hours apart if you can — the diff is far more informative than either alone.
3. **Analyse in Eclipse MAT** — run the **Leak Suspects** report; then look at the dominator tree for what's retaining the most memory, and the GC path to the root to see *what's holding the reference*.
4. **Correlate with deploys** — did it start after a release? What changed?

### The usual culprits in a Spring app
| Culprit | Mechanism |
|---|---|
| **Unbounded cache / static collection** | A `static Map` used as a cache with no eviction. The most common leak of all |
| **ThreadLocal not removed** | Pool threads are reused, so the value never becomes unreachable → file 04 §10 |
| **Unclosed resources** | Streams, connections, `EntityManager` outside a container-managed scope |
| **Listeners / callbacks never deregistered** | The registry keeps a strong reference forever |
| **Session storing large objects** | Multiplied by every user |
| **Loading unbounded result sets** | `findAll()` on a table that grew to millions of rows — not strictly a leak, but the same OOM |
| **ClassLoader leak** | Repeated redeploys in an app server; shows as `OutOfMemoryError: Metaspace`, not heap |

### Interview Answer
> "First I'd confirm it's a leak rather than just allocation pressure — a leak means the heap's post-GC baseline keeps rising over time, ending in an OutOfMemoryError, whereas a healthy app sawtooths back to a stable floor. Then I'd take a heap dump, ideally two some hours apart so I can diff them, and analyse it in Eclipse MAT. The Leak Suspects report usually points straight at it, and the dominator tree plus the path to GC roots tells me *what's holding the reference*, which is the actual question. In a Spring application the usual answers are an unbounded static cache with no eviction policy, or a ThreadLocal that isn't cleared — which leaks because pool threads are reused across requests. I'd also make sure production runs with `HeapDumpOnOutOfMemoryError`, because a dump captured at the moment of failure is worth far more than one taken afterwards."

---

## Scenario 8 — "Two users update the same record simultaneously." 🔴 `[REAL]` R9 (Mastercard asked this verbatim at 2 YOE)

### The problem
> "This is the **lost update** problem. User A reads a record, User B reads the same record, A writes, then B writes — and B's write silently overwrites A's changes, based on data that was already stale when B read it. Nothing errors. That's what makes it dangerous."

### Solution 1 — Optimistic locking (the default answer)
```java
@Entity
public class Product {
    @Id private Long id;
    private int stock;

    @Version                       // Hibernate manages this
    private Long version;
}
```
> "With `@Version`, Hibernate adds the version to the WHERE clause of every update: `UPDATE product SET stock=?, version=6 WHERE id=? AND version=5`. If another transaction already committed, the version is no longer 5, zero rows update, and Hibernate throws `OptimisticLockException`. So the second writer is *told* their data was stale instead of silently clobbering. I'd catch it and either retry the operation with fresh data, or return a 409 Conflict telling the user someone else changed the record.
>
> It's called optimistic because it assumes conflicts are rare — no locks are held, so there's no blocking and it scales well. That's the right assumption for most business data."

### Solution 2 — Pessimistic locking (when conflicts are common)
```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("SELECT p FROM Product p WHERE p.id = :id")
Optional<Product> findByIdForUpdate(@Param("id") Long id);   // → SELECT ... FOR UPDATE
```
> "This takes a database row lock, so the second transaction **blocks** until the first commits. It guarantees correctness but serialises access, and holding row locks across a long transaction risks deadlocks and pool exhaustion. I'd use it only where conflicts are genuinely frequent and retrying is expensive — inventory decrement on a flash sale, for example."

### Solution 3 — Atomic conditional update (often the best of all)
```sql
UPDATE product SET stock = stock - 1 WHERE id = ? AND stock >= 1;
```
> "For a simple decrement this is the cleanest option — the read and the write are one atomic statement, so there's no window between checking and acting. I check the affected row count: 0 means it was out of stock, and the database enforced it. No locks held across application code at all."

### Interview Answer
> "That's the lost-update problem: both users read the same version, and the second write silently overwrites the first. My default fix is optimistic locking — a `@Version` column, so Hibernate includes the version in the update's WHERE clause and the stale writer gets an `OptimisticLockException` rather than silently winning. I'd translate that into a 409 Conflict, or retry with fresh data if the operation is safely repeatable. If conflicts are frequent enough that retrying is wasteful I'd use pessimistic locking with `SELECT ... FOR UPDATE`, accepting that it blocks. And for a simple counter like stock, the cleanest answer is a single conditional UPDATE with the condition in the WHERE clause and checking the affected row count — that removes the check-then-act race entirely, because the database evaluates both in one statement."

**Follow-up you should expect:** *"What if the two users are on different service instances?"* → "It doesn't change anything, and that's the point — this is enforced at the database, which is the shared serialisation point. An application-level `synchronized` block would only protect one JVM and would give you a false sense of safety the moment you scale to two instances."

---

## Bonus scenarios worth 5 minutes each

| Scenario | The key move |
|---|---|
| "Service crashes under high traffic but CPU is low" | Low CPU + high latency = **waiting**, not computing. Thread pool exhausted, connection pool exhausted, or blocked on a downstream call. Take a thread dump |
| "`@Transactional` is there but rollback isn't happening" `[REAL]` R16 | Three causes: a **checked** exception (default rollback is unchecked only), **self-invocation** bypassing the proxy, or the exception being **caught and swallowed**. → file 07 Part C §2 |
| "Fast locally, slow only in production" `[REAL]` R16 | **Data volume** (a query fine on 100 rows, terrible on 10M), network latency between app and DB, cold caches, different config, or resource limits in the container |
| "How would you handle 10× traffic?" | Cache → indexes → horizontal scale (stateless) → async the non-critical path → rate limit → read replicas. **In that order**, because each is cheaper than the next |
| "A deployment broke production" | Roll back first, diagnose second. Then: why didn't tests catch it, and what alert would have caught it faster |
