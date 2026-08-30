# 08 — Microservices, Kafka & Redis

Microservices appeared in **6 of 16** dated reports (R1, R3, R4, R9, R12, R13) — but always **shallow at 1–2 YOE**. R3 (Capgemini) asked "explain microservices" and "explain SAGA and CQRS" as *name-the-pattern* questions. R4 asked "how do you ensure communication between microservices" and "what is RestTemplate". R9 asked a candidate to "explain microservices to an 8-year-old."

**Calibration: breadth over depth.** You need confident 60-second answers on ~12 concepts and one real story from your own project. You do **not** need to design a distributed system.

---

## Priority map

| Topic | Priority | Evidence |
|---|---|---|
| Monolith vs microservices + trade-offs | 🔴 | `[REAL]` R3, R9 |
| Service-to-service communication (RestTemplate / WebClient / Feign) | 🔴 | `[REAL]` R4 asked both |
| API Gateway | 🔴 | Universal |
| Service discovery / Eureka | 🔴 | Universal |
| Circuit breaker + what happens when a service is down | 🔴 | Universal; the top scenario question |
| Sync vs async communication | 🟠 | Standard |
| Centralized config | 🟠 | Standard |
| Distributed tracing / correlation ID | 🟠 | Rising |
| Saga pattern | 🟠 | `[REAL]` R3 — but a *definition* answer suffices |
| Retry / timeout / fallback | 🟠 | Pairs with circuit breaker |
| Service-to-service auth | 🟡 | One paragraph |
| CQRS, Event Sourcing | 🟡 | `[REAL]` R3 asked to *name* it. 2 sentences, nothing more |
| Kafka | 🟠 **only if on your resume** | 0/16 dated reports — see file 01 Part E |
| Redis / caching | 🟠 **if on your resume**, else 🟡 | 0/16 dated reports |
| Service mesh, Istio, K8s internals, gRPC | 🟢 | Skip |

---

## 1. Monolith vs Microservices — 🔴 `[REAL]` R3, R9

### Interview Answer
> "A monolith is one deployable containing all the modules; microservices split it into independently deployable services, each owning its own data. The real benefits are independent deployment and scaling — I can scale just the payments service on a sale day, and a change to notifications doesn't require regression-testing the whole application — plus team autonomy and technology freedom per service. The costs are real too: you trade a local method call for a network call that can fail, you lose ACID transactions across services, and you take on operational overhead — service discovery, distributed tracing, config management. For a small team on a new product I'd honestly start with a well-modularised monolith and extract services when a specific scaling or team-boundary need appears."

That last sentence matters. Every 2026 source flags that interviewers now want a *judgement*, not a sales pitch.

### `[REAL]` R9: "Explain microservices to an 8-year-old"
This tests communication, not knowledge. Have this ready:
> "Imagine a restaurant. In one version, one person takes your order, cooks it, makes your drink, and washes up — if they get sick, nothing happens at all. In the other, there's a waiter, a chef, a drinks person, and a dishwasher. Each does one job really well. If the drinks person is busy, the chef keeps cooking. And if lots of people want pizza, you hire a second pizza chef — you don't need a second everything. The catch is that they now have to talk to each other, so you need a good system for passing orders around."

### The comparison table
| | Monolith | Microservices |
|---|---|---|
| Deployment | One unit | Independent per service |
| Scaling | Whole app | Per service |
| Data | One shared DB | **Database per service** |
| Transactions | ACID | Eventual consistency / Saga |
| Failure | All-or-nothing | Isolated — if you build it right |
| Debugging | Stack trace | Distributed tracing |
| Best for | Small teams, early products, tight coupling | Large teams, differing scale needs |

**Database per service** is the constraint people forget. Say it explicitly: *"Each service owns its data and no other service touches its tables — otherwise you have a distributed monolith, which has all the costs and none of the benefits."*

---

## 2. Service-to-service communication — 🔴 `[REAL]` R4 (both questions)

### The three options
```java
// 1. RestTemplate — synchronous, blocking. In maintenance mode since Spring 5.
@Bean RestTemplate restTemplate(RestTemplateBuilder b) {
    return b.setConnectTimeout(Duration.ofSeconds(2))
            .setReadTimeout(Duration.ofSeconds(5)).build();   // ALWAYS set timeouts
}
ResponseEntity<UserDto> r = restTemplate.getForEntity("http://user-service/users/{id}", UserDto.class, id);

// 2. WebClient — non-blocking, from Spring WebFlux, works fine in an MVC app.
//    The recommended replacement for RestTemplate.
UserDto user = webClient.get().uri("/users/{id}", id)
    .retrieve().bodyToMono(UserDto.class)
    .timeout(Duration.ofSeconds(3)).block();

// 3. OpenFeign — declarative. Write an interface, get an HTTP client.
@FeignClient(name = "user-service", fallback = UserClientFallback.class)
public interface UserClient {
    @GetMapping("/users/{id}")
    UserDto getUser(@PathVariable Long id);
}
```

### `[REAL]` R4: "What is RestTemplate?"
> "It's Spring's synchronous HTTP client for calling other services — `getForObject`, `postForEntity`, and so on. It's been in maintenance mode since Spring 5 with no new features; the recommended replacement is `WebClient`, which supports both non-blocking and blocking use. The most important thing about `RestTemplate` in practice is that **it has no timeouts by default** — an unresponsive downstream service will block your thread indefinitely and eventually exhaust your request thread pool. I always configure connect and read timeouts."

That "no default timeout" point is the difference between a textbook answer and an operational one.

### `[REAL]` R4: "How do you ensure communication between microservices?"
> "It depends on whether the caller needs an answer. For a **synchronous** query — the order service needs user details to build a response — I'd use a Feign client, which resolves the service through discovery, load-balances, and lets me attach a circuit breaker and fallback. For anything that doesn't need an immediate answer — sending a confirmation email, updating a search index, triggering analytics — I'd go **asynchronous** over Kafka or RabbitMQ, because it decouples the services: the order service completes even if the notification service is down, and the event is processed when it recovers."

### Feign vs RestTemplate — 🔴 the direct comparison
> "Feign removes the boilerplate: I declare an interface with the remote API's signatures and Spring generates the client. It integrates with service discovery so I use the logical service name instead of a host, gets client-side load balancing, and plugs into Resilience4j for circuit breaking and fallbacks. `RestTemplate` needs all of that wired manually. Feign's cost is that it's another abstraction — error handling goes through a decoder and the exceptions are less obvious."

### Sync vs async — 🟠
| | Synchronous (REST/Feign) | Asynchronous (Kafka/Rabbit) |
|---|---|---|
| Caller | Waits for a response | Fires and continues |
| Coupling | Temporal — both must be up | Decoupled — broker buffers |
| Failure | Propagates immediately | Retried later |
| Consistency | Immediate | Eventual |
| Use for | Queries needing an answer now | Events, notifications, side effects |

**Rule to state:** *"Query synchronously, notify asynchronously."*

---

## 3. Service discovery / Eureka — 🔴

> "In a dynamic environment, service instances come and go and their IPs change, so hardcoding hosts doesn't work. With Eureka, each service registers itself with the registry on startup and sends heartbeats; a client that wants `user-service` asks the registry — or more often uses a cached local copy of the registry — and gets the current instance list, then load-balances across them client-side with Spring Cloud LoadBalancer. If an instance stops heartbeating, Eureka evicts it and traffic stops going there."

**Client-side vs server-side discovery** 🟡: Eureka + Spring Cloud LoadBalancer is *client-side* — the caller picks the instance. A Kubernetes `Service` or an AWS load balancer is *server-side* — the caller hits one address and the infrastructure routes. Worth saying: **"On Kubernetes I'd usually skip Eureka entirely, because K8s Services and DNS already do discovery and load balancing."** That shows you know the tool is contextual.

---

## 4. API Gateway — 🔴

> "The gateway is the single entry point for clients. It routes requests to the right service, so clients don't need to know the internal topology, and it's the natural place for cross-cutting concerns: authentication and token validation, rate limiting, CORS, request/response logging, and correlation-ID injection. Doing those once at the edge beats implementing them in every service. It also lets me aggregate — one client call that fans out to three services — and version or reshape the public API independently of internal services."

Say **Spring Cloud Gateway** (reactive, current) rather than Zuul (legacy).

**The caveat that shows maturity:** *"It's a single point of failure and can become a bottleneck, so it needs to be replicated and kept thin. And I'd keep business logic out of it — a gateway that starts making decisions becomes a distributed monolith's control centre."*

---

## 5. Resilience: circuit breaker, retry, timeout, fallback — 🔴

### Circuit breaker — states
```
CLOSED ──(failure rate > threshold)──> OPEN ──(after waitDuration)──> HALF_OPEN
   ^                                                                      │
   └──────────(trial calls succeed)─────────────────────────────────────┘
                          (trial calls fail) ──> back to OPEN
```
- **CLOSED** — normal; calls pass through, failures counted in a sliding window.
- **OPEN** — the threshold was breached; calls **fail immediately** without attempting the network. This is the point: fail fast instead of piling up threads waiting on a dead service.
- **HALF_OPEN** — after a wait, let a limited number of trial calls through to test recovery.

```java
@CircuitBreaker(name = "userService", fallbackMethod = "getUserFallback")
@Retry(name = "userService")
@TimeLimiter(name = "userService")
public UserDto getUser(Long id) { return userClient.getUser(id); }

private UserDto getUserFallback(Long id, Throwable t) {
    log.warn("user-service unavailable for id={}, serving degraded response", id, t);
    return UserDto.unknown(id);        // or read from cache
}
```

### Interview Answer
> "A circuit breaker stops your service from repeatedly calling a dependency that's already failing. Without it, every request to a dead downstream service waits for its timeout, so your request threads and connections pile up and *your* service goes down too — that's a cascading failure. The breaker tracks the failure rate; when it crosses a threshold it opens and calls fail instantly with a fallback. After a wait it goes half-open and lets a few trial calls through to see if the dependency recovered. I'd use Resilience4j, which is the current library since Hystrix went into maintenance."

### Retry, timeout, and the order they compose — the depth answer
> "The three work together and the ordering matters. **Timeout** bounds how long any single call can take — without it, retry and circuit breaking are meaningless because the call never returns. **Retry** handles transient failures, but only for **idempotent** operations, and with **exponential backoff plus jitter**, otherwise every client retries in lockstep and you create a thundering herd on a service that's already struggling. The **circuit breaker** wraps the retries, so once a dependency is clearly down you stop retrying entirely. I'd retry twice on a GET; I would not blindly retry a POST unless it carries an idempotency key."

Naming *jitter* and *idempotent retries only* is a strong differentiator.

### "What happens when Service B is down?" — 🔴 the #1 scenario question
Answer as a sequence:
> "It depends on what I built. Without protection: Service A's calls to B hang until the socket timeout, request threads accumulate, the thread pool exhausts, and A stops responding to *all* requests — including ones that never needed B. That's the cascade.
>
> With protection: the timeout fires quickly, the circuit breaker sees a failure rate above threshold and opens, and subsequent calls fail instantly and hit the fallback. What the fallback does depends on the business case — for a product page missing its reviews, I return the page without reviews and the user barely notices (graceful degradation). For something essential like payment authorisation, I fail the request with a clear 503 and a `Retry-After`, rather than silently pretending it succeeded.
>
> If the call didn't need to be synchronous at all, the better design is to publish an event to Kafka instead — then B being down just means the message waits in the topic and is processed on recovery, with zero user impact. Meanwhile alerting fires on the open circuit so someone actually fixes B."

**Cover: cascade → timeout → breaker → fallback → degrade vs fail → async alternative → alerting.** That's a complete answer.

---

## 6. Distributed transactions & Saga — 🟠 `[REAL]` R3

### Interview Answer (a definition-level answer is enough at your level)
> "You can't use a normal ACID transaction across services, because each owns its own database and there's no shared transaction manager — and two-phase commit is generally avoided because it blocks and doesn't scale. The Saga pattern breaks a business transaction into a sequence of local transactions, each with a **compensating action** that semantically undoes it. If step 3 fails, you run the compensations for steps 2 and 1. So instead of rollback you get *semantic* undo — you don't erase the payment, you issue a refund."

**Two flavours:**
- **Choreography** — services publish events and react to each other's. No central coordinator, loosely coupled, but the overall flow isn't written down anywhere and gets hard to follow past ~4 steps.
- **Orchestration** — a coordinator service tells each participant what to do and handles failures. The flow is explicit and debuggable; the cost is a central component.

> "For a short flow I'd use choreography; past three or four steps I'd want orchestration because you need to be able to *see* the state machine."

**The outbox pattern** — a strong bonus (and it answers "what if the DB commits but the event isn't published?"):
> "The dual-write problem is that writing to your database and publishing to Kafka aren't atomic — one can succeed and the other fail. The outbox pattern fixes it: in the **same local transaction** as the business write, insert a row into an `outbox` table. A separate relay process (or change-data-capture with Debezium) reads that table and publishes to Kafka. Now the event can't be lost, because it's committed with the data."

### CQRS — `[REAL]` R3 asked it by name. Two sentences, then stop:
> "CQRS separates the write model from the read model — commands and queries use different models, and often different data stores, so each can be optimised independently. It's useful when read and write loads are very asymmetric or when reads need a shape that's expensive to derive from the normalised write schema. The cost is eventual consistency between the two and a lot more moving parts, so it's not a default."

**Do not volunteer Event Sourcing.** If asked: "Event sourcing stores the sequence of state-changing events as the source of truth and derives current state by replaying them. It gives you a complete audit log and time travel, at the cost of complexity in schema evolution and querying."

---

## 7. Centralized config, logging, tracing — 🟠

**Config:** "Spring Cloud Config Server serves configuration from a Git repo, so config is versioned, auditable, and shared across services and environments — and with `@RefreshScope` plus an actuator refresh, some values can change without a redeploy. On Kubernetes the equivalent is ConfigMaps and Secrets. The important principle either way is that config lives outside the artifact, so the same image is promoted from dev to prod."

**Logging + tracing:** "In a distributed system a single user action spans several services, so a stack trace in one service isn't enough. I use a **correlation/trace ID** generated at the gateway and propagated in a header through every downstream call, put into the MDC so it appears on every log line. Logs go as structured JSON to a central store — ELK or Loki — so I can filter by trace ID and see the whole request across services. For latency breakdown, Micrometer Tracing with Zipkin or Jaeger shows a span per service so I can see *which* hop was slow. Metrics go to Prometheus and are visualised in Grafana."

Being able to say **trace ID → MDC → central log store → span timeline** is exactly the "observability" trend the 2026 sources flag.

**Service-to-service auth** 🟡: "Inside the trust boundary I'd use OAuth2 client credentials — each service gets its own token from an auth server and validates incoming tokens against it — or mTLS if the platform provides it. What I wouldn't do is trust an internal call just because it came from inside the network, or forward the end user's token blindly to every service, since that gives each service the user's full privileges."

---

# PART B — Kafka

**Read file 01 Part E first.** Kafka appeared in **zero** of my 16 dated reports. Prepare this section *only* if Kafka is on your resume or in the JD — and then only to this depth.

## The 12 concepts, at the right level

| Concept | The answer |
|---|---|
| **What is Kafka** | A distributed, append-only commit log. Producers append records to topics; consumers read at their own pace. Unlike a traditional queue, **messages aren't deleted when consumed** — they're retained by policy (7 days by default) and a consumer just holds a position |
| **Topic** | A named stream of records |
| **Partition** | The unit of parallelism and ordering. A topic is split into partitions; each is an ordered, immutable sequence. **Ordering is guaranteed *within* a partition, never across a topic** |
| **Offset** | A consumer's position in a partition. Committing an offset says "I've processed up to here" |
| **Producer** | Appends records. The **key** determines the partition (`hash(key) % partitions`), so all records with the same key land in the same partition and stay ordered relative to each other |
| **Consumer group** | Consumers sharing a `group.id` split the partitions between them. **Max useful parallelism = number of partitions** — a 6-partition topic supports at most 6 active consumers in a group; a 7th sits idle |
| **Broker / cluster** | A broker stores partitions and serves reads/writes; a cluster of brokers gives fault tolerance |
| **Replication** | Each partition has a leader and followers. `replication.factor=3` survives 2 broker failures. `acks=all` means the producer waits for all in-sync replicas |
| **Consumer lag** | How far behind the latest offset a consumer is. **The number-one Kafka metric to monitor** — growing lag means consumption is slower than production |
| **Delivery semantics** | At-most-once (commit before processing — can lose), **at-least-once** (process then commit — can duplicate; the normal default), exactly-once (transactions; more overhead) |
| **Idempotent consumer** | Since at-least-once means duplicates, the consumer must be idempotent — dedupe on a business key or message ID, or make the operation naturally idempotent (an upsert rather than an insert) |
| **Retry + DLT** | Retry transient failures with backoff; after N attempts publish to a **Dead Letter Topic** so one poison message doesn't block the partition forever |

### Spring Kafka essentials
```java
@KafkaListener(topics = "orders", groupId = "inventory-service")
public void consume(OrderEvent event, Acknowledgment ack) {
    if (processedRepo.existsById(event.eventId())) { ack.acknowledge(); return; }  // dedupe
    inventoryService.reserve(event);
    processedRepo.save(new Processed(event.eventId()));
    ack.acknowledge();                                    // manual commit AFTER processing
}
```

### The three questions you're most likely to get
1. **"How do you guarantee ordering?"** → "Only within a partition. So I choose a partition key that groups the records that must stay ordered — for order events, the order ID. All events for that order go to one partition and stay in sequence. Global ordering across a topic would need a single partition, which destroys parallelism."
2. **"What if a consumer fails midway?"** → "Because I commit offsets after processing, an uncommitted message is redelivered when the group rebalances. That means at-least-once, so my consumer has to be idempotent. If it fails repeatedly, retry with backoff and then route to a dead letter topic."
3. **"Kafka vs RabbitMQ?"** → "RabbitMQ is a traditional message broker — it routes messages to queues and deletes them after acknowledgement, with rich routing. Kafka is a distributed log — messages are retained, consumers pull and track their own offsets, and multiple independent consumer groups can read the same stream. Kafka for high-throughput event streaming and replay; RabbitMQ for complex routing and per-message task queues."

**Do not prepare:** KRaft vs ZooKeeper internals, log compaction internals, exactly-once transaction protocol, Kafka Streams topologies, Schema Registry compatibility modes. If asked, say honestly that you haven't worked at that level.

---

# PART C — Redis / Caching

Same calibration: **0/16 dated reports**, but it's a natural follow-up to "how did you improve performance?" — which is a question you *will* get.

## Why cache — 🟠
> "To avoid repeating expensive work. A database round trip is milliseconds; a Redis lookup is sub-millisecond and in memory. Caching is right when data is read far more often than written and slightly stale data is acceptable — reference data, product details, computed aggregates, user sessions. It's wrong for data that must be exactly current, like an account balance at the moment of a transaction."

## The concepts

| Term | Meaning |
|---|---|
| **Cache hit / miss** | Found in cache / had to go to the source. **Hit ratio is the metric that tells you if caching is working** |
| **TTL** | Time to live — the entry expires automatically. The simplest and most robust invalidation strategy |
| **Eviction** | What happens when memory is full. Redis policies: `allkeys-lru` (most common), `allkeys-lfu`, `volatile-ttl`, `noeviction` |
| **Cache-aside** | The app checks the cache, and on a miss loads from the DB and populates it. **This is what Spring's `@Cacheable` does** |
| **Write-through** | Write to cache and DB together — consistent, slower writes |
| **Write-behind** | Write to cache, flush to DB asynchronously — fast, risks data loss |
| **Distributed cache** | Shared across instances (Redis) vs local per-JVM (Caffeine). With a local cache each instance has its own copy and they drift |

## Spring implementation
```java
@Cacheable(value = "products", key = "#id")
public ProductDto getProduct(Long id) { ... }        // check cache → miss → run → store

@CachePut(value = "products", key = "#dto.id")
public ProductDto update(ProductDto dto) { ... }     // ALWAYS runs, then updates the cache

@CacheEvict(value = "products", key = "#id")
public void delete(Long id) { ... }                  // removes the entry

@CacheEvict(value = "products", allEntries = true)
public void reloadCatalog() { ... }
```

**Config points worth mentioning:**
> "Two things I'd always configure. First, a **per-cache TTL** via `RedisCacheManager` — product details can be stale for an hour, live inventory can't be stale for more than a few seconds, so one global TTL is wrong. Second, the **serializer**: the default is JDK serialization, which stores an opaque binary blob that's unreadable in `redis-cli` and breaks the moment the cached class's fields change between deployments. I switch to a JSON serializer so cached values are human-readable and tolerant of field additions."

That serializer point is a genuinely good, specific detail.

## Cache invalidation — the hard part
> "The classic problem is a write that updates the database but leaves a stale entry in the cache. TTL is the simplest defence — bounded staleness with no coordination. Beyond that, explicit eviction on write with `@CacheEvict` handles single-instance cases, but with multiple app instances and a *local* cache you'd need a pub/sub invalidation message; with Redis as a shared cache one eviction covers everyone, which is one reason I'd prefer it. The failure mode to watch is a **cache stampede**: a popular key expires and a hundred concurrent requests all miss and hit the database at once. Mitigations are a short lock so only one request recomputes, or staggering TTLs with jitter."

## Real scenarios to have ready
- **"How did you improve API performance?"** → "Our product detail endpoint queried three tables per request for data that changed maybe twice a day. I added `@Cacheable` with a 30-minute TTL in Redis, and evicted the key on the admin update path. p95 went from ~180 ms to ~20 ms and database load on that endpoint dropped by well over 90%."
- **"What if Redis goes down?"** → "By default Spring throws and the request fails — which is unacceptable, because a *cache* outage shouldn't be an *application* outage. I'd configure a `CacheErrorHandler` that logs and falls through to the database, so a Redis failure degrades performance instead of availability. That does mean the DB has to survive the full uncached load, which is worth load-testing."
- **"Where else have you used Redis?"** → Distributed rate limiting (`INCR` + `EXPIRE`), a JWT denylist keyed by `jti` with TTL equal to the token's remaining life, a distributed lock (with the caveat that naive `SETNX` locking has correctness edge cases), and session storage.
