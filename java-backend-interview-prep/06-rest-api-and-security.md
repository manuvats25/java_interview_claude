# 06 — REST APIs, Exception Handling, Spring Security & JWT

Two sections. REST semantics are cheap points that get asked constantly (`[REAL]` R1 HTTP 204, R3 GET/POST/PUT/PATCH + idempotency, R9 REST vs SOAP). Security is the **rising** area — and R1, the report closest to your profile, spent three questions on it.

---

# PART A — REST API

## Priority map

| Topic | Priority | Evidence |
|---|---|---|
| HTTP methods + idempotency | 🔴 | `[REAL]` R3 asked verbatim |
| Status codes (the 12 that matter) | 🔴 | `[REAL]` R1 asked "what is 204" |
| Global exception handling `@ControllerAdvice` | 🔴 | `[REAL]` R4 asked verbatim |
| Validation + error responses | 🔴 | Universal follow-up |
| DTO vs Entity | 🔴 | Always follows "design an API" |
| `@PathVariable` / `@RequestParam` / `@RequestBody` | 🔴 | `[REAL]` R11 listed them |
| `ResponseEntity` | 🟠 | Standard |
| REST principles / statelessness | 🟠 | `[REAL]` R9 (REST vs SOAP) |
| Pagination, sorting, filtering | 🟠 | Practical, commonly probed |
| API versioning | 🟠 | Standard design follow-up |
| Idempotency implementation | 🟠 | Scenario 4 in file 10 |
| HATEOAS, full Richardson maturity model | 🟢 | Academic. Know the term "HATEOAS" only |

---

## 1. REST principles — 🟠

> "REST is an architectural style over HTTP. The constraints I actually care about day to day: it's **resource-oriented** — nouns in URLs, verbs as HTTP methods; it's **stateless** — every request carries everything needed to serve it, with no server-side session, which is what lets me run 10 instances behind a load balancer without sticky sessions; it uses a **uniform interface** — standard methods and status codes so clients don't need bespoke knowledge; and responses are explicitly **cacheable** or not."

**REST vs SOAP** `[REAL]` R9:
| | REST | SOAP |
|---|---|---|
| Style | Architectural style | Strict protocol |
| Format | Usually JSON | XML only |
| Contract | OpenAPI (optional) | WSDL (mandatory) |
| Transport | HTTP | HTTP, SMTP, JMS… |
| Overhead | Light | Heavy envelope |
| Built-in | Relies on HTTP semantics | WS-Security, WS-AtomicTransaction |

> "REST is preferred because it's lighter, JSON parses faster and is smaller than an XML envelope, it's cacheable via HTTP semantics, and it's far easier to consume from browsers and mobile. SOAP still makes sense where you need built-in WS-Security or formal contracts — I've mostly seen it in older banking and telecom integrations."

**URL design rules:** plural nouns (`/api/v1/orders`), no verbs (`/getOrders` is wrong), nest for real ownership (`/orders/{id}/items`), max ~2 levels of nesting, use query params for filtering not path segments.

---

## 2. HTTP methods and idempotency — 🔴 `[REAL]` R3 (Capgemini, Dec 2024, asked verbatim)

| Method | Purpose | Safe | Idempotent | Typical success |
|---|---|---|---|---|
| `GET` | Read | ✅ | ✅ | 200 |
| `POST` | Create / non-idempotent action | ❌ | ❌ | 201 + `Location` |
| `PUT` | Full replace (or create at a known URI) | ❌ | ✅ | 200 / 204 |
| `PATCH` | Partial update | ❌ | ❌ *(not inherently)* | 200 |
| `DELETE` | Remove | ❌ | ✅ | 204 |

### Interview Answer
> "**Safe** means no side effects — GET only reads. **Idempotent** means making the same call N times leaves the server in the same state as making it once. GET, PUT and DELETE are idempotent; POST isn't, because two POSTs create two resources. PUT replaces the whole resource, so sending it twice gives the same final state. PATCH applies a partial change — and it's **not** idempotent in general, because an operation like `{"op":"increment","value":1}` compounds; it's only idempotent if the patch body is a set of absolute values."

That PATCH nuance is the follow-up most candidates miss. Also worth saying:

> "Idempotent doesn't mean the *response* is identical — `DELETE` on an already-deleted resource may return 404 rather than 204. It means the **server state** is the same."

**PUT vs PATCH in practice:**
```
PUT /api/v1/users/42        →  {"name":"Ravi","email":"r@x.com","phone":"999"}
   Full replacement. Omitted fields are NULLED. That's the trap.

PATCH /api/v1/users/42      →  {"phone":"888"}
   Only phone changes.
```

**Follow-ups**
- `[REAL]` R3: *"What does idempotent mean?"* → above.
- `[INFERRED]` Why does idempotency matter practically? → **Retries.** If a client times out it doesn't know whether the server processed the request. It can safely retry an idempotent one. For POST you need an explicit idempotency key — see file 10, Scenario 4.
- `[INFERRED]` Is DELETE idempotent if it returns 404 the second time? → Yes. State is unchanged; only the status differs.

---

## 3. Status codes — 🔴 `[REAL]` R1 asked "what is HTTP 204"

Know these twelve cold:

| Code | Meaning | When you'd return it |
|---|---|---|
| **200** OK | Success with a body | GET, PUT, PATCH |
| **201** Created | Resource created | POST — **include a `Location` header** |
| **202** Accepted | Accepted for async processing | Queued job; not done yet |
| **204** No Content | Success, deliberately empty body | **DELETE**, or PUT when you return nothing |
| **400** Bad Request | Malformed/invalid input | Validation failure |
| **401** Unauthorized | **Not authenticated** — who are you? | Missing/expired/invalid token |
| **403** Forbidden | **Authenticated but not permitted** | Valid token, insufficient role |
| **404** Not Found | Resource doesn't exist | Unknown ID |
| **405** Method Not Allowed | Wrong verb on a valid path | POST to a read-only endpoint |
| **409** Conflict | State conflict | Duplicate email, optimistic-lock failure |
| **422** Unprocessable Entity | Syntactically fine, semantically invalid | Business rule violation |
| **429** Too Many Requests | Rate limited | Throttling — add `Retry-After` |
| **500** Internal Server Error | Unhandled server fault | **Never leak the stack trace** |
| **503** Service Unavailable | Temporarily down / circuit open | Dependency unavailable |

**The 401 vs 403 distinction is asked constantly.** One sentence: *"401 means I don't know who you are; 403 means I know who you are and you still can't do this."*

`[REAL]` R1's actual question — **204**: "Success, and there is deliberately no response body. I return it from DELETE, and from PUT when the client doesn't need the updated resource back. The client must not expect content, and any body sent with a 204 is ignored."

---

## 4. Request mapping annotations — 🔴 `[REAL]` R11

```java
@RestController
@RequestMapping("/api/v1/orders")
public class OrderController {

    // /api/v1/orders/42
    @GetMapping("/{id}")
    public OrderDto get(@PathVariable Long id) { ... }

    // /api/v1/orders?status=SHIPPED&page=0&size=20
    @GetMapping
    public Page<OrderDto> list(@RequestParam(defaultValue = "ALL") String status,
                               Pageable pageable) { ... }

    @PostMapping
    public ResponseEntity<OrderDto> create(@Valid @RequestBody CreateOrderRequest req,
                                           @RequestHeader("X-Correlation-Id") String cid) { ... }
}
```

| Annotation | Binds from | Use for |
|---|---|---|
| `@PathVariable` | URL path segment | **Identifying** a resource — required by nature |
| `@RequestParam` | Query string | **Filtering / paging / optional** inputs |
| `@RequestBody` | Request body (JSON → object via Jackson) | POST/PUT/PATCH payloads |
| `@RequestHeader` | Header | Correlation ID, auth, content negotiation |

> "The rule I use: if it identifies the resource it's a path variable; if it modifies how the collection is queried it's a request param. Path variables are mandatory; request params should have sensible defaults."

### `ResponseEntity` — 🟠
> "`ResponseEntity` gives me full control over status, headers and body, rather than always returning 200 with a body. I use it when the status varies — 201 with a `Location` header on create, 204 on delete — and return the plain DTO when the answer is always 200, because that's cleaner to read."

```java
return ResponseEntity.created(URI.create("/api/v1/orders/" + dto.id())).body(dto);  // 201
return ResponseEntity.noContent().build();                                          // 204
return ResponseEntity.status(HttpStatus.CONFLICT).body(error);                      // 409
```

---

## 5. DTO vs Entity — 🔴

> "I never expose JPA entities from a controller. Four reasons: **security** — an entity carries every column, so you leak `passwordHash`, internal flags and audit fields, and on the way in you're vulnerable to mass assignment where a client sets `role: ADMIN`; **coupling** — a column rename becomes a breaking API change; **serialization problems** — lazy associations trigger `LazyInitializationException` or serialise an entire object graph, and bidirectional relationships cause infinite recursion; and **shape mismatch** — the API often needs a flattened or combined view that no single entity matches."

```java
public record OrderDto(Long id, String customerName, BigDecimal total, String status) {}
public record CreateOrderRequest(@NotNull Long customerId,
                                 @NotEmpty List<@Valid OrderItemRequest> items) {}
```
Mapping: MapStruct (compile-time, fast, type-safe) or hand-written mappers. Say you avoid ModelMapper's reflection-based magic for anything performance-sensitive.

---

## 6. Validation + error responses — 🔴

```java
public record CreateUserRequest(
    @NotBlank(message = "name is required")             String name,
    @Email(message = "must be a valid email")           String email,
    @Min(value = 18, message = "must be 18 or older")   int age,
    @Pattern(regexp = "^[0-9]{10}$")                    String phone,
    @NotNull @Valid                                     AddressRequest address  // nested
) {}
```
`@Valid` on the parameter triggers it. Without `@Valid` the annotations do **nothing** — a very common bug and a good thing to point out.

**Validation vs constraint layers** `[INFERRED]`: bean validation catches *format*; business rules ("email already registered") need a service-layer check and a 409. Don't claim annotations cover everything.

### Global exception handling — 🔴 `[REAL]` R4 asked verbatim: *"How do you handle exceptions globally in Spring Boot?"*

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ApiError> handleValidation(MethodArgumentNotValidException ex,
                                                     HttpServletRequest req) {
        Map<String, String> fields = ex.getBindingResult().getFieldErrors().stream()
            .collect(Collectors.toMap(FieldError::getField,
                                      f -> Objects.requireNonNullElse(f.getDefaultMessage(), "invalid"),
                                      (a, b) -> a));
        return ResponseEntity.badRequest()
            .body(new ApiError(400, "VALIDATION_FAILED", "Request validation failed",
                               req.getRequestURI(), Instant.now(), fields));
    }

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ApiError> handleNotFound(ResourceNotFoundException ex,
                                                   HttpServletRequest req) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
            .body(ApiError.of(404, "RESOURCE_NOT_FOUND", ex.getMessage(), req));
    }

    @ExceptionHandler(DataIntegrityViolationException.class)
    public ResponseEntity<ApiError> handleConflict(DataIntegrityViolationException ex,
                                                   HttpServletRequest req) {
        return ResponseEntity.status(HttpStatus.CONFLICT)
            .body(ApiError.of(409, "CONFLICT", "Resource already exists", req));
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiError> handleAll(Exception ex, HttpServletRequest req) {
        String traceId = MDC.get("traceId");
        log.error("Unhandled exception traceId={}", traceId, ex);   // full detail to LOGS
        return ResponseEntity.internalServerError()
            .body(ApiError.of(500, "INTERNAL_ERROR",
                  "Something went wrong. Reference: " + traceId, req));  // sanitised to CLIENT
    }
}
```

### Interview Answer
> "I use `@RestControllerAdvice` — a global interceptor for exceptions thrown from any controller — with `@ExceptionHandler` methods per exception type. Spring picks the most specific handler. That gives me one consistent error contract across the whole API instead of try/catch in every controller. The two things I care about: the response shape is identical for every error — timestamp, status, an application error code, a human message, the path, and field-level details for validation — and I **log the full stack trace but never return it**, because it leaks class names, framework versions and sometimes SQL. Instead I return a trace ID the client can quote in a support ticket."

**Common mistake.** Returning 200 with `{"success": false}`. Say explicitly that you use HTTP status codes properly — clients, proxies and monitoring all depend on them.

**Follow-ups**
- `[INFERRED]` `@ControllerAdvice` vs `@RestControllerAdvice`? → The latter adds `@ResponseBody`, so return values serialise to JSON. Use it for REST APIs.
- `[INFERRED]` How do you scope an advice? → `@RestControllerAdvice(basePackages = "com.app.api.v2")` or `assignableTypes`.
- `[INFERRED]` Does it catch exceptions from filters? → **No.** Filters run before `DispatcherServlet`, so a JWT filter throwing an exception bypasses `@ControllerAdvice` entirely. You need an `AuthenticationEntryPoint`/`AccessDeniedHandler` or to handle it in the filter. **This is an excellent thing to know** — it's the cause of "my 401 returns an HTML error page instead of JSON".
- `[INFERRED]` `ProblemDetail`? → RFC 7807, first-class in Spring 6/Boot 3 (`ErrorResponse`, `ProblemDetail`). Mentioning it signals currency.

---

## 7. Pagination, sorting, filtering — 🟠

```java
@GetMapping
public Page<OrderDto> list(@RequestParam(required = false) String status,
                           @PageableDefault(size = 20, sort = "createdAt",
                                            direction = Sort.Direction.DESC) Pageable pageable) {
    return service.search(status, pageable);
}
// GET /api/v1/orders?status=SHIPPED&page=0&size=20&sort=createdAt,desc
```
`Page<T>` gives `content`, `totalElements`, `totalPages`, `number`, `size`.

**The depth answer** `[INFERRED]`:
> "`Page` runs a second `COUNT` query for the total, which gets expensive on large tables. If the UI doesn't need a total count I return `Slice`, which only fetches size+1 rows to know whether there's a next page. And for very large or real-time datasets I'd use **keyset (cursor) pagination** — `WHERE created_at < :lastSeen ORDER BY created_at DESC LIMIT 20` — because `OFFSET 100000` makes the database scan and discard 100,000 rows, and rows shifting between pages cause duplicates or skips with offset paging."

Always **cap the page size** server-side (`spring.data.web.pageable.max-page-size`), or a client requesting `size=1000000` becomes your outage.

---

## 8. API versioning — 🟠

| Strategy | Example | Verdict |
|---|---|---|
| **URI path** | `/api/v1/orders` | Most common; visible, cache-friendly, easy to route at the gateway. **My default** |
| Query param | `/api/orders?version=1` | Easy but pollutes params |
| Custom header | `X-API-Version: 1` | Clean URLs, harder to test/cache |
| Accept header | `Accept: application/vnd.app.v1+json` | "Most RESTful", least practical |

> "I default to URI versioning because it's explicit and trivially routable at the gateway. The more important point is *when* to version: additive changes — a new optional field, a new endpoint — are backward-compatible and don't need a new version. I only bump the version for breaking changes: removing or renaming a field, changing a type, or changing required-ness. And I'd keep v1 running with a deprecation header and a sunset date rather than breaking clients."

---

## 9. Scenario — "How would you design an API?" 🔴

Use this 8-point structure; it works for any resource they name:

1. **Resource & URL** — `/api/v1/orders`, plural nouns.
2. **Operations & methods** — POST create (201 + Location), GET list (paginated), GET by id, PUT/PATCH update, DELETE (204).
3. **Contracts** — request/response DTOs, never entities. Define the error shape once.
4. **Validation** — bean validation at the edge, business rules in the service, 400 vs 422 vs 409.
5. **AuthN/AuthZ** — JWT bearer token, `@PreAuthorize` per endpoint, ownership checks.
6. **Non-functionals** — pagination with a capped size, rate limiting (429), timeouts, idempotency key on POST.
7. **Observability** — correlation ID, structured logs, latency + error-rate metrics.
8. **Evolution** — versioning strategy, additive changes, deprecation policy.

`[REAL]` R10 (PayPal) asked exactly this at 2.5 YOE: *design Login/SignUp/Profile REST APIs with authentication and authorization, define classes, methods, DB tables and justify the DB choice.* Rehearse that specific one — it's the archetype.

**"What happens when your API receives 10,000 requests?"** `[COMMON]` — answer as a chain, not a number:
> "First I'd ask over what period — 10,000 concurrent is a very different problem from 10,000 per minute. Assuming a burst: requests queue at the load balancer, then hit Tomcat, which by default has 200 worker threads and an accept queue of 100 — beyond that connections are refused. Each in-flight request holds a DB connection from Hikari, which defaults to 10, so the real bottleneck is almost always the connection pool, not threads. The mitigations in order: cache reads so most requests never touch the DB; make sure queries are indexed so connections are released fast; size the pool against what the database can actually handle rather than making it huge; rate-limit at the gateway and return 429; scale horizontally since the service is stateless; and push anything non-critical to a queue and return 202. I'd verify with a load test rather than guess."

---

# PART B — Spring Security & JWT

`[REAL]` R1 asked: *"how does JWT work"*, *"explain the authentication layer in your project"*, and *"should token refresh logic live in the frontend or backend?"* — three of thirteen questions. This is not optional.

## 1. Authentication vs Authorization — 🔴

> "**Authentication is who you are** — verifying identity, usually with credentials. **Authorization is what you're allowed to do** — checking permissions for an already-identified user. In HTTP terms that's 401 versus 403. Authentication happens once at login; authorization happens on every request."

## 2. Session vs token authentication — 🔴

| | Session (stateful) | JWT (stateless) |
|---|---|---|
| Server state | Session store holds the session | **None** — token is self-contained |
| Client holds | Opaque session ID in a cookie | The signed token |
| Scaling | Needs sticky sessions or a shared store (Redis) | Any instance can verify — just needs the key |
| Revocation | **Easy** — delete the session | **Hard** — valid until expiry unless you keep a denylist |
| Size | Tiny cookie | Larger, sent on every request |
| CSRF | Vulnerable (cookies auto-send) | Not, if sent in an `Authorization` header |

> "The trade-off is revocation versus scalability. Sessions give you instant logout but need shared state; JWT scales horizontally with zero shared state but you can't invalidate a token before it expires. The standard resolution is short-lived access tokens — 15 minutes — plus a long-lived refresh token you *can* revoke because it's stored server-side."

Being able to state that trade-off crisply is the whole question.

## 3. JWT structure — 🔴

```
eyJhbGciOiJIUzI1NiJ9 . eyJzdWIiOiIxMjMiLCJyb2xlcyI6WyJVU0VSIl0sImV4cCI6MTcwMH0 . 3Tj_Fh8s...
└──── HEADER ────┘   └────────────── PAYLOAD ──────────────┘   └── SIGNATURE ──┘
```
Three Base64Url-encoded parts separated by dots:
- **Header** — `{"alg":"HS256","typ":"JWT"}`
- **Payload (claims)** — registered: `sub` (subject/user id), `iss`, `aud`, `exp` (expiry), `iat`, `jti` (token id). Plus custom claims like `roles`.
- **Signature** — `HMACSHA256(base64(header) + "." + base64(payload), secret)`

**The point candidates get wrong, and it's the killer follow-up:**
> "Base64 is **encoding, not encryption** — anyone can decode the payload and read every claim. A JWT guarantees *integrity*, not confidentiality: the signature proves it wasn't tampered with and came from someone holding the key. So I never put anything sensitive in a JWT — no passwords, no PII beyond an ID. If I need confidentiality I'd use JWE, but usually the answer is just to keep secrets out of the token."

`[INFERRED]` *HS256 vs RS256?* → HS256 is symmetric: one secret, used to sign and verify — fine when the same service does both. RS256 is asymmetric: private key signs, public key verifies — necessary when multiple services must verify tokens they didn't issue, so you distribute only the public key. In microservices, RS256.

`[INFERRED]` *`alg: none` attack?* → An attacker sets the algorithm to `none` and strips the signature. Any correct library rejects this, but you should never trust the algorithm from the token header — pin the expected algorithm server-side.

---

## 4. THE COMPLETE REQUEST FLOW — 🔴

This is the answer to "explain the authentication layer in your project." **Learn to draw it.**

### Phase 1 — Login (once)

```
1. Client → POST /api/auth/login  { "email": "...", "password": "..." }
        WHY: credentials sent once, over TLS, to a public endpoint

2. AuthController → AuthenticationManager.authenticate(
                       new UsernamePasswordAuthenticationToken(email, rawPassword))
        WHY: delegate to Spring's authentication machinery instead of hand-rolling it

3. ProviderManager → DaoAuthenticationProvider
        WHY: ProviderManager holds a list of AuthenticationProviders and tries each;
             this is what lets you mix DAO, LDAP and OAuth providers in one app

4. DaoAuthenticationProvider → UserDetailsService.loadUserByUsername(email)
        WHY: your hook into your own user table. Returns a UserDetails with the
             ENCODED password and the user's authorities

5. PasswordEncoder.matches(rawPassword, encodedPassword)
        WHY: BCrypt hashes the raw input with the SAME SALT stored inside the stored hash
             and compares. Passwords are NEVER decrypted — hashing is one-way

6. On success → JwtService.generateToken(userDetails)
        - sign with the secret/private key
        - claims: sub = userId, roles, iat, exp (15 min)
        WHY: the signature is what makes the token trustworthy on later requests

7. Also generate a REFRESH token (long-lived, e.g. 7 days), persist it (DB/Redis)
        WHY: it must be revocable, so unlike the access token it CANNOT be stateless

8. Response → { accessToken, refreshToken, expiresIn }
```

### Phase 2 — Every subsequent request

```
9.  Client → GET /api/v1/orders
             Authorization: Bearer eyJhbGci...
        WHY: the header, not a cookie — no automatic sending means no CSRF exposure

10. Request enters the Servlet container
        → DelegatingFilterProxy ("springSecurityFilterChain")
        WHY: a servlet-level filter that delegates into the Spring context, so security
             filters can be Spring beans with injected dependencies

11. → FilterChainProxy → picks the matching SecurityFilterChain
        WHY: you can have different rules for /api/** vs /admin/** vs static resources

12. → JwtAuthenticationFilter (extends OncePerRequestFilter)
        a. read the Authorization header; if absent/not "Bearer ", just continue the chain
        b. parse and VALIDATE the token:
             - signature matches (not tampered)
             - exp not passed (not expired)
             - iss/aud as expected
        c. load or reconstruct UserDetails, build an authenticated
             UsernamePasswordAuthenticationToken with the authorities
        d. SecurityContextHolder.getContext().setAuthentication(authToken)
        WHY OncePerRequestFilter: guarantees it runs exactly once per request even
             with forwards/includes, so you don't authenticate twice
        WHY SecurityContextHolder: it's a ThreadLocal, so any code later in the SAME
             thread — controller, service, @PreAuthorize — can read the current user
             without it being passed as a parameter

13. → AuthorizationFilter
        reads Authentication from SecurityContextHolder, delegates to AuthorizationManager,
        which evaluates the configured rules (.requestMatchers("/admin/**").hasRole("ADMIN"))
        WHY: authorization is a separate concern from authentication — the same
             identity may pass one endpoint and fail another

14. If unauthenticated → AuthenticationEntryPoint → 401
    If authenticated but not permitted → AccessDeniedHandler → 403
        WHY: ExceptionTranslationFilter converts AuthenticationException → 401
             and AccessDeniedException → 403. This is the 401/403 distinction in code

15. → DispatcherServlet → HandlerMapping → your Controller
        @PreAuthorize("hasRole('ADMIN')") is checked here by a METHOD-level AOP proxy
        WHY: URL rules are coarse; method security expresses fine-grained and
             ownership rules like @PreAuthorize("#id == authentication.principal.id")

16. → Service layer (can read SecurityContextHolder for the current user)
    → Repository → Database

17. Response returns; SecurityContextHolder is CLEARED at the end of the request
        WHY: the thread goes back to Tomcat's pool. If the context weren't cleared,
             the NEXT request on that thread would inherit the previous user's identity.
             This is the ThreadLocal leak from file 04 §10 — and it's a security bug,
             not just a memory one
```

### Phase 3 — Refresh
```
18. Access token expires → API returns 401
19. Client → POST /api/auth/refresh { refreshToken }
20. Server validates the refresh token AGAINST THE STORE (it's stateful on purpose),
    checks it isn't revoked, issues a new access token
    (best practice: ROTATE — issue a new refresh token and invalidate the old one,
     so a stolen refresh token is detectable when the old one is reused)
21. Client retries the original request with the new access token
```

### `[REAL]` R1's actual question: *"Should token refresh logic live in the frontend or backend?"*
> "Both have a part, and the split matters. The **backend owns validation and issuance** — the `/refresh` endpoint verifies the refresh token against its store, checks revocation, and mints the new access token. That must never be client-side, because only the server holds the signing key and the revocation state. The **frontend owns the orchestration** — typically an HTTP interceptor that catches a 401, calls `/refresh` once, and retries the original request, with a mutex so ten parallel 401s trigger one refresh rather than ten. The refresh token itself is best kept in an httpOnly, Secure, SameSite cookie rather than localStorage, because localStorage is readable by any XSS. So: refresh *logic* is backend, refresh *triggering* is frontend."

That's a complete, opinionated answer to a question that trips up most 1–2 YOE candidates.

---

## 5. Password encoding — 🔴

```java
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder(12);          // strength (log rounds)
}
```
> "I use BCrypt. It's a deliberately **slow**, adaptive hash — the work factor is tunable, so as hardware gets faster you raise it. It generates a random salt per password and stores it inside the hash string itself, which defeats rainbow tables and means two users with the same password have different hashes. Passwords are hashed, never encrypted — there's no decrypt step; `matches()` re-hashes the input with the stored salt and compares. MD5 and SHA-256 are wrong for passwords precisely because they're **fast**, which is what an attacker wants. Argon2 is the modern alternative."

**Never say** "we encrypt passwords." Say **hash**. Interviewers listen for that word.

`[INFERRED]` *`DelegatingPasswordEncoder`?* → Spring's default: stores hashes prefixed like `{bcrypt}$2a$...`, so you can migrate algorithms without invalidating existing passwords.

---

## 6. Roles vs authorities, and method security — 🟠

> "An **authority** is any granted permission string. A **role** is just an authority with the `ROLE_` prefix by convention. `hasRole('ADMIN')` automatically prepends the prefix and checks `ROLE_ADMIN`; `hasAuthority('ROLE_ADMIN')` requires the full string. Mixing those up is a classic cause of an unexpected 403 — the token has `ADMIN` but the check wants `ROLE_ADMIN`."

That's a real debugging insight and feeds directly into Scenario 5 in file 10.

```java
@PreAuthorize("hasRole('ADMIN')")
public void deleteUser(Long id) { ... }

@PreAuthorize("hasAnyRole('ADMIN','MANAGER') or #id == authentication.principal.id")
public UserDto getUser(Long id) { ... }     // ownership check — users see only themselves
```
Requires `@EnableMethodSecurity` (Boot 3; `@EnableGlobalMethodSecurity` in older versions).

## 7. Modern config (Spring Boot 3) — 🟠

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
@RequiredArgsConstructor
public class SecurityConfig {
    private final JwtAuthenticationFilter jwtFilter;

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http
            .csrf(csrf -> csrf.disable())                       // stateless API + no cookies
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**", "/actuator/health").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated())                  // deny-by-default: put this LAST
            .exceptionHandling(e -> e
                .authenticationEntryPoint(jsonAuthEntryPoint)   // JSON 401, not an HTML page
                .accessDeniedHandler(jsonAccessDeniedHandler))  // JSON 403
            .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class)
            .build();
    }
}
```
Two things to narrate: **`WebSecurityConfigurerAdapter` is removed in Spring Security 6** — you declare a `SecurityFilterChain` bean instead. And **rule order matters** — the first matching rule wins, so `anyRequest().authenticated()` goes last.

`[INFERRED]` *Why disable CSRF?* → "CSRF exploits the browser automatically attaching **cookies**. With a stateless API where the token travels in an `Authorization` header the browser attaches nothing automatically, so the attack doesn't apply. If I were using cookie-based auth I would absolutely keep CSRF protection on." Never answer "because it was throwing errors."

---

## 8. Security follow-up tree

```
How does JWT work?                                       [REAL] R1
 ├─> What's inside a JWT? (3 parts)
 │    └─> Is it encrypted? → NO, only signed. Base64 ≠ encryption
 │         └─> So what stops tampering? → the signature
 │              └─> HS256 vs RS256? → symmetric vs asymmetric; RS256 for microservices
 ├─> How do you validate it? → signature, exp, iss/aud
 │    └─> Where does that happen? → OncePerRequestFilter before the controller
 │         └─> What if the header is missing? → continue the chain unauthenticated;
 │              the AuthorizationFilter then rejects it. Don't throw in the filter
 ├─> How do you log a user out with a stateless token?
 │    └─> You can't invalidate it directly → short expiry + refresh token,
 │         or a denylist in Redis keyed by `jti` with TTL = remaining lifetime
 │         └─> Doesn't a denylist make it stateful again? → Yes, deliberately.
 │              It's a small, TTL-bounded store, not a full session store
 ├─> Where should the client store the token?
 │    └─> localStorage is XSS-readable; httpOnly cookie is safer but needs CSRF care
 └─> Access token vs refresh token — why two?
      └─> Where should refresh logic live?                [REAL] R1
```
