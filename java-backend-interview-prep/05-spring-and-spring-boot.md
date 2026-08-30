# 05 — Spring Framework & Spring Boot

Spring Boot appeared in **6 of 16** dated reports (R4, R5, R8, R9, R11, R12) — joint-highest with Java 8. Unlike Java 8 it's rarely a coding round; it's a conversation, and the interviewer is testing whether you understand the framework or just use it.

---

## Priority map

| Topic | Priority | Evidence |
|---|---|---|
| `@SpringBootApplication` → the 3 annotations → startup flow | 🔴 | `[REAL]` R5 "how Spring Boot works", R11 |
| Auto-configuration internals | 🔴 | The #1 depth-probe in every 2026 Spring source |
| IoC / DI + why constructor injection | 🔴 | Universal; called an "elimination question" by 2026 sources |
| Stereotype annotations (`@Component`/`@Service`/`@Repository`/`@RestController`) | 🔴 | `[REAL]` R11 listed them explicitly |
| Bean scopes — especially singleton + thread safety | 🔴 | Connects to the concurrency answer |
| Global exception handling (`@ControllerAdvice`) | 🔴 | `[REAL]` R4 asked verbatim — see file 06 |
| Spring vs Spring Boot / Spring MVC vs Spring Boot | 🔴 | `[REAL]` R9, R11 |
| Bean lifecycle + `@PostConstruct`/`@PreDestroy` | 🟠 | On the 2026 LinkedIn checklist |
| `@Qualifier` / `@Primary` | 🟠 | Standard follow-up to `@Autowired` |
| `@Bean` vs `@Component`, `@Configuration` | 🟠 | Standard |
| Profiles + externalised config | 🟠 | Practical, always relevant |
| AOP + proxy mechanics | 🟠 | `[REAL]` R11 (Infosys asked AOP) — and it explains the `@Transactional` trap |
| Embedded server | 🟠 | Cheap point |
| Actuator | 🟡 | Name 4 endpoints, move on |
| Starter dependencies / BOM | 🟡 | 2 sentences |
| Logging config | 🟡 | `[REAL]` R9 asked "logging configuration preferences" |
| `ApplicationContext` vs `BeanFactory` | 🟡 | One line |
| Spring Boot 3 / jakarta migration | 🟡 | Awareness only |
| Custom starters, `BeanFactoryPostProcessor`, `@Conditional` authoring | 🟢 | Skip |
| Spring WebFlux | 🟢 | Skip unless JD |

---

## 1. IoC and Dependency Injection — 🔴

### Interview Answer
> "Inversion of Control means the framework controls object creation and wiring instead of my code doing `new`. Dependency Injection is how Spring implements it — I declare what a class needs, and the container supplies it. The practical payoff is testability and loose coupling: my `OrderService` depends on a `PaymentGateway` interface, so in production Spring injects the real one and in a unit test I pass a mock, without changing the service at all."

### Internal Logic — the container startup flow
```
main() → SpringApplication.run()
 → create ApplicationContext
 → ComponentScan finds @Component/@Service/@Repository/@Controller classes
 → BeanDefinitions registered (metadata: class, scope, dependencies, init/destroy methods)
 → BeanFactoryPostProcessors run  (e.g. property placeholder resolution)
 → for each singleton BeanDefinition:
       instantiate → inject dependencies → BeanPostProcessors → ready
 → ApplicationContext refreshed, events published
```
A **BeanDefinition** is the key concept: Spring doesn't create objects during scanning, it registers *recipes*. Everything (proxying, scoping, lazy init) is a decision made against that recipe later.

### The three injection types — and why constructor wins 🔴

```java
// ✅ Constructor injection — the correct default
@Service
public class OrderService {
    private final PaymentGateway gateway;
    private final OrderRepository repo;

    public OrderService(PaymentGateway gateway, OrderRepository repo) {   // @Autowired optional
        this.gateway = gateway;
        this.repo = repo;
    }
}

// ⚠️ Field injection — concise, but avoid
@Autowired private PaymentGateway gateway;

// ⚠️ Setter injection — only for genuinely optional dependencies
@Autowired public void setGateway(PaymentGateway g) { this.gateway = g; }
```

**Four reasons constructor injection is better** — give at least three:
1. **Immutability** — fields can be `final`, so the dependency can never be swapped at runtime.
2. **Guaranteed initialisation** — the object cannot exist in a half-built state; there's no window where a dependency is null.
3. **Testability without Spring** — `new OrderService(mockGateway, mockRepo)` in a plain JUnit test. With field injection you need reflection or a Spring context.
4. **It makes bad design visible** — a constructor with 8 parameters *looks* wrong, so it pressures you to split the class. Field injection hides that.

Also: since Spring 4.3, `@Autowired` is **optional** on a single constructor. Say that — it shows currency.

**Circular dependency** `[INFERRED]`: with constructor injection Spring **fails fast at startup** with `BeanCurrentlyInCreationException`. With field injection it silently succeeds via the three-level singleton cache, hiding a design problem. Spring Boot 2.6+ disallows circular references by default. The real fix is to extract the shared logic into a third bean, not to add `@Lazy`.

### Common Mistake
Saying "IoC and DI are the same thing." IoC is the principle; DI is one implementation of it. Also: calling field injection "fine for small projects" — interviewers hear that as "I haven't had to unit test."

### Follow-ups
- `[INFERRED]` What happens if two beans implement the same interface? → `NoUniqueBeanDefinitionException`. Fix with `@Primary` (a default winner) or `@Qualifier("beanName")` (explicit choice at the injection point). `@Qualifier` beats `@Primary` when both are present.
- `[INFERRED]` `@Resource` vs `@Autowired`? → `@Autowired` is Spring's, resolves **by type** then falls back to name. `@Resource` is Jakarta's, resolves **by name** then type.
- `[INFERRED]` Can you inject a prototype into a singleton? → Naively you get one instance forever, injected once at singleton creation. Fix with `ObjectProvider<T>`, a `@Lookup` method, or scoped proxies.

---

## 2. `@SpringBootApplication` and what happens at startup — 🔴 `[REAL]` R5, R11

**This is the flagship Spring Boot question. Don't answer it in one sentence.**

### Interview Answer
> "`@SpringBootApplication` is a convenience meta-annotation combining three things: `@Configuration`, which marks the class as a source of bean definitions; `@ComponentScan`, which scans the current package and everything below it for stereotype annotations; and `@EnableAutoConfiguration`, which is where the real magic is — it tells Boot to configure beans based on what's on the classpath."

### The full startup flow — say this when they ask "what happens when the application starts"
```
1. main() calls SpringApplication.run(App.class, args)
2. Boot deduces the application type — SERVLET / REACTIVE / NONE — from the classpath
     (spring-webmvc present → servlet web app)
3. ApplicationContext created (AnnotationConfigServletWebServerApplicationContext)
4. Environment prepared: application.properties/yml, profiles, env vars,
     command-line args merged by precedence
5. @ComponentScan registers your beans as BeanDefinitions
6. @EnableAutoConfiguration imports auto-configuration classes (details below)
7. Conditions evaluated — @ConditionalOnClass / @ConditionalOnMissingBean etc.
8. Surviving auto-config classes register their beans
9. Singleton beans instantiated, dependencies injected, lifecycle callbacks fired
10. Embedded Tomcat starts, DispatcherServlet registered and mapped to "/"
11. ApplicationRunner / CommandLineRunner beans execute
12. ApplicationReadyEvent published → app serving traffic
```

**Order matters in one specific way worth mentioning:** auto-configuration is applied **after** your own beans are registered, which is exactly why `@ConditionalOnMissingBean` lets your definitions win.

### Auto-configuration internals — 🔴 the depth probe

> "`@EnableAutoConfiguration` imports `AutoConfigurationImportSelector`. That reads a list of candidate configuration classes from a file inside every jar on the classpath — in Spring Boot 2 it was `META-INF/spring.factories`, and **in Spring Boot 3 it's `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`**. Each candidate class carries `@Conditional` annotations, and Boot evaluates them to decide whether to apply it. So it's not magic — it's a big list of conditional configuration classes, filtered against your classpath and your existing beans."

Knowing the Boot 3 filename change is a genuine differentiator — most candidates still say `spring.factories`.

**The conditions that matter:**

| Annotation | Fires when |
|---|---|
| `@ConditionalOnClass` | A class is on the classpath (e.g. `DataSource`) |
| `@ConditionalOnMissingBean` | You haven't defined that bean yourself ← **this is the back-off mechanism** |
| `@ConditionalOnProperty` | A property has a given value |
| `@ConditionalOnWebApplication` | It's a web app |
| `@ConditionalOnBean` | Another bean exists |

**Concrete example to give:**
> "If I add `spring-boot-starter-data-jpa`, that pulls in HikariCP and Hibernate. `DataSourceAutoConfiguration` sees `DataSource` on the classpath, sees I've set `spring.datasource.url`, and sees I haven't defined a `DataSource` bean myself — so it creates a Hikari pool for me. The moment I define my own `@Bean DataSource`, `@ConditionalOnMissingBean` makes Boot back off. That's the whole model: convention with an override."

**How to debug it** — the answer to "how would you find out why a bean wasn't created":
> "Run with `--debug` or set `debug=true`. Boot prints the **Condition Evaluation Report** — a Positive matches / Negative matches / Exclusions listing that tells you exactly which auto-configuration applied and, for the ones that didn't, *which condition failed*. That's usually a one-minute diagnosis."

`[INFERRED]` follow-ups: *How do you disable one?* → `@SpringBootApplication(exclude = DataSourceAutoConfiguration.class)` or `spring.autoconfigure.exclude=`. *Why would you?* → Most commonly to run without a database in a test slice or a batch app.

### Starter dependencies — 🟡
> "A starter is a curated dependency descriptor — it brings in a compatible set of libraries plus the matching auto-configuration. `spring-boot-starter-web` gives me Spring MVC, Jackson, validation, and embedded Tomcat in one line. The versions come from the Spring Boot BOM inherited via `spring-boot-starter-parent`, so I never specify versions for managed dependencies and never hit version conflicts between Spring modules."

### Spring vs Spring Boot — 🔴 `[REAL]` R9, R11

| | Spring | Spring Boot |
|---|---|---|
| Configuration | Explicit — XML or `@Configuration` for everything | Auto-configuration based on classpath |
| Server | Deploy a WAR to external Tomcat | Embedded server, runnable JAR |
| Dependencies | Manage versions yourself | Starters + BOM |
| Boilerplate | High (DispatcherServlet, ViewResolver, DataSource, TransactionManager all by hand) | Near zero |
| Production tooling | Add it yourself | Actuator built in |

> "Spring Boot isn't a different framework — it *is* Spring, plus opinionated defaults, auto-configuration, embedded servers, and starters. The one-line version: Spring gives you the building blocks; Boot assembles them for you and lets you override anything."

**Spring MVC vs Spring Boot** `[REAL]` R11 — note this is a *category error* question and calling that out scores points: "Spring MVC is the web framework — DispatcherServlet, controllers, request mapping. Spring Boot is a bootstrapping layer that can auto-configure Spring MVC, among many other things. They're not alternatives; a Boot web app *uses* Spring MVC."

---

## 3. Stereotype annotations — 🔴 `[REAL]` R11

| Annotation | Layer | Anything extra? |
|---|---|---|
| `@Component` | Generic | The base — the others are meta-annotated with it |
| `@Service` | Business logic | **No extra behaviour.** Purely semantic |
| `@Repository` | Persistence | **Real behaviour:** exception translation |
| `@Controller` | Web (returns view names) | Handled by `DispatcherServlet` |
| `@RestController` | REST API | `@Controller` + `@ResponseBody` on every method |

**The question behind the question** is usually *"is there a functional difference?"*:
> "`@Service` is purely semantic — technically identical to `@Component`. `@Repository` is the one with actual behaviour: it enables `PersistenceExceptionTranslationPostProcessor`, which converts vendor-specific exceptions like Hibernate's `ConstraintViolationException` or a raw `SQLException` into Spring's `DataAccessException` hierarchy. That means my service layer catches `DataIntegrityViolationException` and doesn't care whether the persistence provider is Hibernate, JDBC, or JPA."

`@RestController` = `@Controller` + `@ResponseBody`, so return values are serialised straight to the response body by `HttpMessageConverter` (Jackson for JSON) rather than resolved as a view name.

`[INFERRED]` *Why use `@Service` if it does nothing?* → Readability and intent, and it gives you a precise pointcut target for AOP or component scanning filters.

### `@Bean` vs `@Component` — 🟠
| | `@Component` | `@Bean` |
|---|---|---|
| Where | On your own class | On a method inside `@Configuration` |
| Control | Spring instantiates it | **You** write the instantiation |
| Use for | Classes you own | **Third-party classes you can't annotate** — e.g. `RestTemplate`, `ObjectMapper`, `ModelMapper` |

```java
@Configuration
public class AppConfig {
    @Bean
    public RestTemplate restTemplate(RestTemplateBuilder builder) {
        return builder.setConnectTimeout(Duration.ofSeconds(2))
                      .setReadTimeout(Duration.ofSeconds(5))
                      .build();      // ALWAYS set timeouts — see file 08
    }
}
```

**`@Configuration` vs `@Component` for config classes** `[INFERRED]` — a genuinely good depth question:
> "`@Configuration` classes are CGLIB-proxied so that inter-bean method calls are intercepted. If `beanA()` calls `beanB()` inside a `@Configuration` class, you get the **singleton** `beanB`, not a new instance. That's called *full* mode. With `@Configuration(proxyBeanMethods = false)` — or `@Component` — you get *lite* mode: no proxy, and calling `beanB()` really does execute the method again, creating a second object. Lite mode starts faster, which is why Boot's own auto-configurations use it."

---

## 4. Bean lifecycle — 🟠

```
1.  Instantiate (constructor)
2.  Populate properties / inject dependencies
3.  *Aware callbacks: BeanNameAware → BeanClassLoaderAware → BeanFactoryAware → ApplicationContextAware
4.  BeanPostProcessor.postProcessBeforeInitialization()
5.  @PostConstruct
6.  InitializingBean.afterPropertiesSet()
7.  Custom init-method (@Bean(initMethod="..."))
8.  BeanPostProcessor.postProcessAfterInitialization()   ← AOP PROXIES ARE CREATED HERE
    ──── bean is in service ────
9.  @PreDestroy
10. DisposableBean.destroy()
11. Custom destroy-method
```

**The single most valuable fact here:** step 8 is where `@Transactional`, `@Async`, `@Cacheable` and every other AOP proxy gets wrapped around your bean. `BeanPostProcessor` is the extension point that makes all of Spring's declarative features work. Saying that connects three topics at once.

**Practical note:** prefer `@PostConstruct` over `InitializingBean` — no framework coupling. And `@PreDestroy` only runs on graceful shutdown, never on `kill -9`, and never for prototype-scoped beans (Spring hands those over and forgets them).

### Bean scopes — 🔴 (because of the thread-safety angle)

| Scope | One instance per | Notes |
|---|---|---|
| `singleton` | Container | **Default.** One per context, not per JVM |
| `prototype` | Injection/lookup | Spring does **not** manage its destruction |
| `request` | HTTP request | Web only |
| `session` | HTTP session | Web only |
| `application` | ServletContext | Web only |

**The interview point — and it's a big one:**
> "The default is singleton, which means **one instance shared by every request thread**. So a `@Service` must be stateless — any mutable instance field is a race condition waiting to happen. That's the practical link between Spring and thread safety: I keep state in method parameters and local variables, which are per-thread on the stack, and my beans hold only immutable collaborators."

That answer merges Spring and concurrency and is exactly what "elimination question on DI + thread safety" means in the 2026 sources.

---

## 5. AOP and the proxy concept — 🟠 `[REAL]` R11 (Infosys asked AOP)

### Interview Answer
> "AOP separates cross-cutting concerns — transactions, security, logging, caching — from business logic. Instead of putting a `beginTransaction`/`commit` in every method, I annotate and Spring weaves the behaviour in. Spring implements it with **runtime proxies**: when a bean has an AOP-eligible annotation, a `BeanPostProcessor` wraps it in a proxy that runs the advice before and after delegating to the real object."

### Terminology (know these five)
| Term | Meaning |
|---|---|
| Aspect | The module of cross-cutting concern |
| Join point | A point where advice can apply — in Spring, always a **method execution** |
| Pointcut | Expression selecting join points |
| Advice | The action: `@Before`, `@After`, `@AfterReturning`, `@AfterThrowing`, `@Around` |
| Weaving | Linking aspects to targets — Spring does it at **runtime** via proxies |

### Internal Logic — the two proxy types
- **JDK dynamic proxy** — used when the bean implements an interface. Creates a proxy implementing the same interfaces.
- **CGLIB** — used when there is no interface. Generates a **subclass** at runtime.

Spring Boot sets `spring.aop.proxy-target-class=true` by default, so CGLIB is the norm now.

### **The consequence that gets asked constantly** — self-invocation
```java
@Service
public class OrderService {
    public void placeOrder(Order o) {
        validate(o);
        saveOrder(o);       // ❌ internal call — bypasses the proxy → NO TRANSACTION
    }
    @Transactional
    public void saveOrder(Order o) { ... }
}
```
> "The proxy wraps the bean from the outside. When `placeOrder` calls `saveOrder` internally, that's a plain `this.saveOrder()` call on the target object — it never goes through the proxy, so the `@Transactional` advice never runs. This silently produces no transaction, which is one of the hardest bugs to spot. The fixes are: move the annotated method to a different bean, inject a self-reference, or use `AopContext.currentProxy()`. I'd choose the first — the others are workarounds for a layering problem."

**Also implied by proxying:** CGLIB can't proxy `final` classes or `final`/`private`/`static` methods, so `@Transactional` on a `private` method silently does nothing.

This one explanation answers AOP, `@Transactional`, `@Async`, and `@Cacheable` follow-ups simultaneously. It's the highest-leverage thing in this file.

**Real project example:**
> "I wrote an `@Around` aspect that logged method name, arguments, and execution time for every public method in our service package, and put the correlation ID in the MDC. It replaced dozens of hand-written log statements and gave us consistent timing data for finding slow methods."

---

## 6. Configuration, profiles and properties — 🟠

### `application.properties` vs `application.yml`
Functionally identical; YAML is hierarchical and supports multiple documents in one file, so it's less repetitive. Properties files are flat and win when values contain awkward characters. One caveat: `@PropertySource` doesn't support YAML.

### Profiles
```yaml
# application.yml
spring:
  profiles:
    active: dev
---
spring:
  config:
    activate:
      on-profile: dev
  datasource:
    url: jdbc:mysql://localhost:3306/orders
---
spring:
  config:
    activate:
      on-profile: prod
  datasource:
    url: ${DB_URL}          # from environment — never hardcode prod secrets
```
```java
@Bean @Profile("!prod")
public MockPaymentGateway mockGateway() { ... }
```
Activate with `-Dspring.profiles.active=prod` or `SPRING_PROFILES_ACTIVE=prod`.

### Type-safe configuration — prefer this over `@Value`
```java
@ConfigurationProperties(prefix = "payment")
@Validated
public record PaymentProps(@NotBlank String apiUrl, @Positive int timeoutMs, int retries) {}
```
> "I prefer `@ConfigurationProperties` over `@Value` because it's type-safe, groups related settings, supports JSR-303 validation so the app **fails at startup** on bad config rather than at 3 a.m., and it's easy to bind in tests. `@Value` is fine for a single one-off value."

### Property precedence (highest wins) — 🟡
command-line args → `SPRING_APPLICATION_JSON` → OS environment variables → external `application-{profile}.yml` → packaged `application-{profile}.yml` → external `application.yml` → packaged `application.yml` → `@PropertySource` → defaults.

The practical takeaway to state: **environment variables override packaged config**, which is what makes the same JAR deployable to every environment — the 12-factor answer.

---

## 7. Embedded server — 🟠

> "Boot embeds Tomcat by default — the server is a library inside my JAR rather than a container I deploy into. `java -jar app.jar` starts a servlet container programmatically and registers the `DispatcherServlet`. It makes the app self-contained, which is exactly what you want for containers and microservices: one artifact, no external server to install or version-match. I can swap to Jetty or Undertow by excluding `spring-boot-starter-tomcat` and adding the other starter."

Tuning worth naming: `server.port`, `server.tomcat.threads.max` (default 200 — the request thread pool), `server.tomcat.accept-count`, `server.servlet.context-path`.

`[INFERRED]` *Can you still build a WAR?* → Yes: packaging `war` and extend `SpringBootServletInitializer`. Rare now, but banks still ask.

---

## 8. Actuator and logging — 🟡

### Actuator
> "Actuator exposes production-readiness endpoints over HTTP. The ones I use are `/actuator/health` for load-balancer and Kubernetes probes — with liveness and readiness groups — `/actuator/metrics` and the Micrometer Prometheus endpoint for monitoring, `/actuator/info`, and `/actuator/loggers`, which lets me change a log level at runtime without a restart. That last one is genuinely useful during an incident."

**Say this too:** "By default only `health` is exposed over HTTP; you opt in with `management.endpoints.web.exposure.include`. Endpoints like `/env`, `/heapdump` and `/threaddump` leak sensitive data, so they must be secured or kept off the public port — I put management on a separate port and behind auth."

That security caveat is what distinguishes a real answer from a memorised list.

### Logging — `[REAL]` R9 asked "logging configuration preferences"
> "Boot uses SLF4J as the facade with Logback as the default implementation, so I code against SLF4J and could swap to Log4j2 without touching a class. I configure levels per package in `application.yml` — `logging.level.com.myapp=DEBUG` — and in production I log **structured JSON** to stdout so the container runtime ships it to ELK. I never log with string concatenation; I use parameterised logging (`log.debug("order {} failed", id)`) so the string is only built if that level is enabled. And I never log PII, tokens, or full request bodies."

Add: "I put a **correlation ID** in the MDC via a filter so a single request can be traced across log lines and, in microservices, across services."

---

## 9. Quick answers — 🟡

- **`ApplicationContext` vs `BeanFactory`** → `BeanFactory` is the basic DI container with lazy initialisation. `ApplicationContext` extends it and adds eager singleton instantiation, event publishing, internationalisation, and AOP integration. You always use `ApplicationContext`.
- **`@ComponentScan` default** → the package of the `@SpringBootApplication` class and everything beneath. This is why the main class must sit at the **root package**; a bean in a sibling package is silently not found.
- **`CommandLineRunner` vs `ApplicationRunner`** → both run after startup; the former gets `String[] args`, the latter gets parsed `ApplicationArguments`.
- **`@Transactional`** → see file 07. It's Spring's most-asked annotation and belongs with the persistence discussion.
- **Spring Boot 3** → Java 17 baseline, `javax.*` → `jakarta.*`, new security config DSL (no `WebSecurityConfigurerAdapter`), `AutoConfiguration.imports` instead of `spring.factories`, built-in Micrometer Observation/tracing.

---

## The `[REAL]` R8 exercise you should actually do

Luxoft's round 2 was: **"write a CRUD operation in Spring Boot"** in 60 minutes on a video call. That is a completely realistic ask and worth rehearsing until you can do it from memory in 15 minutes:

```java
@RestController
@RequestMapping("/api/v1/employees")
@RequiredArgsConstructor
public class EmployeeController {
    private final EmployeeService service;

    @PostMapping
    public ResponseEntity<EmployeeDto> create(@Valid @RequestBody CreateEmployeeRequest req) {
        EmployeeDto created = service.create(req);
        return ResponseEntity.created(URI.create("/api/v1/employees/" + created.id())).body(created);
    }

    @GetMapping("/{id}")
    public EmployeeDto get(@PathVariable Long id) { return service.get(id); }

    @GetMapping
    public Page<EmployeeDto> list(@RequestParam(required = false) String dept, Pageable pageable) {
        return service.list(dept, pageable);
    }

    @PutMapping("/{id}")
    public EmployeeDto update(@PathVariable Long id, @Valid @RequestBody UpdateEmployeeRequest req) {
        return service.update(id, req);
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        service.delete(id);
        return ResponseEntity.noContent().build();     // 204 — see file 06
    }
}
```
Practise saying *why* at each line: DTO not entity, `@Valid`, 201 with a Location header, 204 on delete, `Pageable` for the list. The code is easy; the narration is what's being graded.
