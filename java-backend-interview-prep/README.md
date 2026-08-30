# Java Backend Interview Prep — Research-Backed Study System

**Built for:** Java Backend Developer, 1–2 years experience, job switch
**Stack:** Java, Spring Boot, REST, SQL, JPA/Hibernate, Microservices
**Target:** Product companies + service companies + MNCs (India market)
**Built on:** 2026-08-29

---

## ⚠️ Read this first — honesty about the research

You asked for interview experiences from **the last 1 month**. Here is what actually happened when I searched:

| What I looked for | What I found |
|---|---|
| Candidate write-ups dated Jul–Aug 2026 | **Almost none accessible.** LinkedIn posts are login-gated; Medium returned HTTP 403 to direct fetching; Reddit threads did not surface in search results (SEO-heavy prep sites dominate the index) |
| Dated first-person interview experiences | **Found — but clustered 2022 → Feb 2026.** Best single recent one: a LinkedIn write-up dated **06-02-2026**, Java Developer, **1 year experience**, 45-min Round 1 |
| 2026-dated prep/trend articles (Aug 2026 published) | Found several — useful for *trend direction*, not proof a question was asked |

**So the honest framing of this material is:** the question set below is built from ~15 verifiable dated interview reports (2022–Feb 2026) cross-checked against 2026-published trend analysis, not from a fresh 30-day harvest. That matters less than it sounds — Java backend interview content at 1–2 YOE is remarkably stable year over year. The *new* stuff (Java 17 records, virtual threads awareness, production-scenario questions) is flagged separately in `01-research-and-trends.md`.

Every question in this material carries a tag:

- `[REAL]` — reported by a named, dated candidate write-up. Source cited.
- `[COMMON]` — appears across multiple curated 2026 prep sources and matches the pattern of `[REAL]` questions. Very likely, not proven.
- `[INFERRED]` — my own follow-up, written to train the conversation depth interviewers actually push to. Never presented as "was asked."

---

## The files

| # | File | What's in it |
|---|---|---|
| 01 | `01-research-and-trends.md` | The raw research log, every real question found with its source + date, frequency analysis, trend report, overrated topics |
| 02 | `02-core-java.md` | OOP, collections internals, String, equals/hashCode, exceptions, memory & GC |
| 03 | `03-java8-and-modern-java.md` | Lambdas, functional interfaces, Streams (with the Problem→Logic→Stream→Traditional→Complexity format), Optional, Java 17 |
| 04 | `04-concurrency.md` | Threads → ExecutorService → synchronized/volatile/Atomic → CompletableFuture → JMM |
| 05 | `05-spring-and-spring-boot.md` | IoC/DI, bean lifecycle, AOP/proxies, auto-configuration internals, profiles, Actuator |
| 06 | `06-rest-api-and-security.md` | REST design, status codes, idempotency, validation, `@ControllerAdvice`, Spring Security + JWT full request flow |
| 07 | `07-persistence-sql-transactions.md` | JDBC, JPA/Hibernate internals, N+1, caching, `@Transactional` propagation/isolation, SQL query bank |
| 08 | `08-microservices-kafka-redis.md` | Service discovery, gateway, Feign, resilience, Saga, Kafka at the right depth, Redis caching |
| 09 | `09-dsa-patterns.md` | The 10 patterns that actually appear, full 11-point breakdown per problem |
| 10 | `10-project-and-scenarios.md` | Project storytelling framework + 8 production scenarios with Problem→Investigation→Root cause→Solution→Answer |
| 11 | `11-output-questions-and-followup-trees.md` | Tricky output questions + the follow-up trees that train real interview conversations |
| 12 | `12-top-100-and-30-day-plan.md` | Ranked Top 100 + 10-phase curriculum + realistic 30-day plan for a working professional |
| 13 | `13-mock-interview-bank.md` | 100 questions across 9 rounds — say "start mock round N" and I'll run it one question at a time |
| 14 | `14-executive-summary.md` | **The condensed version.** Top 20 Java / Top 20 Spring Boot / Top 15 SQL-JPA / Top 15 Microservices / Top 10 Security / Top 10 DSA / Top 10 Project, plus a realistic coverage assessment. Print this one |
| — | `SOURCES.md` | Every source used, with what it actually proves |

---

## Executive summary — if you only have 30 days

### The 10 highest-ROI topics, in order

| # | Topic | Why it's #N |
|---|---|---|
| 1 | **Collections internals — HashMap above all** | Appears in nearly every report I found. It's the single most reliable follow-up ladder interviewers use to test depth. Hashtable vs HashMap vs ConcurrentHashMap was asked verbatim in the Feb 2026 report |
| 2 | **Java 8 Streams + functional interfaces** | Asked in *every* dated report from 2022 to 2026 without exception. Usually as a live coding task ("character frequency using Java 8", "filter students roll > 50") |
| 3 | **Spring Boot: `@SpringBootApplication` → auto-configuration chain** | The universal Spring opener, and the one that separates "I use it" from "I understand it" |
| 4 | **Your own project, end-to-end** | Every single multi-round report includes a project round. It's the highest-scoring, lowest-effort round to prepare, and most candidates wing it |
| 5 | **JPA/Hibernate: lazy loading + N+1 problem** | The most-cited Hibernate interview question across 2026 sources. Also the best "real production experience" signal at your level |
| 6 | **REST: HTTP methods, status codes, idempotency** | Asked verbatim at Capgemini (Dec 2024) and via HTTP 204 in the Feb 2026 report. Cheap to prepare, always asked |
| 7 | **Exception handling — Java + `@ControllerAdvice`** | Two questions in one: language-level checked/unchecked, and global handling. Both were asked in real reports |
| 8 | **SQL: joins, GROUP BY/HAVING, Nth highest salary** | Almost always one or two written queries. Nth-highest-per-department is the modern version |
| 9 | **JWT auth flow end-to-end** | "How does JWT work" + "explain the authentication layer in your project" were both asked in the Feb 2026 report |
| 10 | **Production scenario debugging** | The fastest-growing category in 2026. "Your app is suddenly slow — how do you debug?" is now a standard question even below senior level |

### What you can realistically expect

If you genuinely prepare the 🔴 MUST MASTER items in this material — meaning you can *speak* them, not just recognise them:

- **Service companies / MNCs (TCS, Infosys, Cognizant, Capgemini, LTIMindtree, Accenture, EPAM):** you should recognise the large majority of what's asked. These interviews are dominated by Core Java + Java 8 + Spring Boot annotations + a couple of SQL/coding questions, which is exactly what this material weights heaviest.
- **Mid-tier product companies:** solid coverage on the Java/Spring rounds. The DSA round is the variable — that's a function of your LeetCode volume, not this document.
- **Top-tier product companies (PayPal, Mastercard-tier and above):** this covers the tech rounds but their DSA + LLD bar needs dedicated separate practice beyond 30 days.

**I'm not going to give you a percentage.** Any specific number would be invented. What I *can* say from the evidence: the questions in this material repeat across companies to a degree that surprised me, and the main variable in outcomes at 1–2 YOE isn't coverage — it's whether you can talk about your own project convincingly for 20 minutes.

---

## How to use this

1. Read `01-research-and-trends.md` first. It tells you what's actually being asked and why the priorities are what they are.
2. Follow the 30-day plan in `12-top-100-and-30-day-plan.md`. Don't read files 02–11 linearly — the plan sequences them for you.
3. Every 🔴 question: practice saying the **Interview Answer** out loud in 30–60 seconds. Reading is not preparing.
4. When ready, ask me: **"Start mock round 1"** (or any round 1–9) and I'll interview you one question at a time, push follow-ups, and score you.

---

## Priority legend used throughout

| Tag | Meaning | How to study it |
|---|---|---|
| 🔴 **MUST MASTER** | High frequency **and** deep follow-ups. Getting this wrong loses the round | Internals + code + your own project example |
| 🟠 **MUST KNOW** | Commonly asked, but shallow. A clean 45-second answer is enough | Definition + one example + one trade-off |
| 🟡 **BASIC** | Occasional. Know what it is and when you'd use it | One paragraph. Don't go deep |
| 🟢 **SKIP FOR NOW** | Low ROI at 1–2 YOE. Costs more time than it returns | Know the name exists. Move on |
