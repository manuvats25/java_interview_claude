# 13 — Mock Interview Bank (100 Questions, 9 Rounds)

## How to run this

**Say to me: "Start mock round N"** (or "start mock interview" for a full loop) and I'll run it properly:

- One question at a time. I wait for your answer before continuing.
- I'll push **follow-ups** based on what you say — including where your answer was thin.
- No hints unless you ask ("hint" or "pass").
- After each round: a score out of 10 per area, what was strong, what was weak, and exactly what to revise.
- Say **"harder"** or **"easier"** any time and I'll recalibrate.
- Say **"model answer"** and I'll give you the answer I was listening for.

**Rules for you:** answer out loud (or type as you'd speak — not as an essay). Aim for 45–90 seconds. If you don't know, say so and reason aloud — that scores better than bluffing, and I'll grade it that way.

---

## Round 1 — Core Java & Java 8 (Q1–15)

1. Explain the difference between an interface and an abstract class, and when you'd choose each. `[REAL]` R5,R7,R9,R11
2. What changed for interfaces in Java 8, and why was that change made? `[REAL]` R1,R7
3. How does a HashMap work internally? Take me through a `put`. `[REAL]` R7,R9,R11
4. What happens on a hash collision, and what changed in Java 8? `[REAL]`
5. Why do `equals()` and `hashCode()` have to be overridden together?
6. What happens if you mutate an object after using it as a HashMap key?
7. HashMap vs Hashtable vs ConcurrentHashMap. `[REAL]` R1,R9
8. String vs StringBuilder vs StringBuffer — which do you use and why? `[REAL]` R6
9. Explain the String pool. What does `new String("x")` create? `[REAL]` R7
10. What are the Java 8 features you've used? `[REAL]` R1,R5,R7,R11
11. Intermediate vs terminal stream operations — and what does "lazy" mean? `[REAL]` R1
12. `map` vs `flatMap` — give me a case where you needed flatMap. `[REAL]` R7
13. Checked vs unchecked exceptions — which do you throw in a service layer, and why? `[REAL]` R7
14. `final` applied to a variable, a method, and a class. `[REAL]` R5
15. Can you override a static method? What actually happens? `[REAL]` R1 (method hiding)

**Live coding for this round** (I'll pick one): character frequency using Java 8 `[REAL]` R4 · group employees by department and find the highest paid in each · filter a list and concatenate fields `[REAL]` R2.

---

## Round 2 — Spring & Spring Boot (Q16–30)

16. What is `@SpringBootApplication`, and what does each part do? `[REAL]` R5,R11
17. Walk me through what happens when a Spring Boot application starts. `[REAL]` R5
18. How does auto-configuration work internally? Where does the list come from?
19. A bean isn't being created and you don't know why. How do you debug it?
20. Spring vs Spring Boot. And Spring MVC vs Spring Boot — are they alternatives? `[REAL]` R9,R11
21. Explain IoC and DI. Why do you prefer constructor injection?
22. What happens if two beans implement the same interface?
23. `@Component` vs `@Service` vs `@Repository` — any functional difference? `[REAL]` R11
24. What's the default bean scope, and what does that imply for thread safety?
25. Walk me through the bean lifecycle. Where do AOP proxies get applied?
26. What is AOP? How does Spring implement it? `[REAL]` R11
27. If a `@Transactional` method is called from another method in the same class, what happens?
28. `@Bean` vs `@Component` — when would you need `@Bean`?
29. How do you manage configuration across environments?
30. What is Actuator, and how would you secure it in production? `[REAL]` R9 (logging variant)

**Live coding:** build a CRUD REST controller from scratch. `[REAL]` R8

---

## Round 3 — SQL, JPA & Hibernate (Q31–45)

31. What is Hibernate and how does it work? `[REAL]` R9
32. JPA vs Hibernate vs Spring Data JPA.
33. What are the entity states, and what's the persistence context?
34. I load an entity, change a field, and never call `save()`. Does it persist? Why?
35. `save()` vs `saveAndFlush()`. And flush vs commit.
36. Explain `@OneToMany` and `@ManyToOne`. What's the owning side? `[REAL]` R11
37. What are the default fetch types for each relationship?
38. What is a `LazyInitializationException` and how do you fix it properly?
39. What is the N+1 problem? How do you detect and fix it?
40. How does `@Transactional` work internally?
41. Does it roll back on every exception?
42. REQUIRED vs REQUIRES_NEW — give me a real use case for the latter.
43. Explain dirty read, non-repeatable read and phantom read.
44. Write: second highest salary. Now: highest paid employee per department. `[REAL]`
45. This query is slow. Walk me through how you'd optimise it. `[REAL]` R16

**Also expect:** find/delete duplicates · customers who never ordered · count per department including empties · `PreparedStatement` vs `Statement` and SQL injection `[REAL]` R9 (cursors/triggers variant) · SQL vs NoSQL `[REAL]` R9.

---

## Round 4 — REST & Security (Q46–60)

46. What is REST? What does statelessness buy you? `[REAL]` R9
47. Difference between GET, POST, PUT and PATCH. `[REAL]` R3
48. What does idempotent mean? Is PATCH idempotent? `[REAL]` R3
49. What is HTTP 204, and when do you return it? `[REAL]` R1
50. 401 vs 403 — what's the difference?
51. `@PathVariable` vs `@RequestParam` — how do you decide? `[REAL]` R11
52. Why would you not return a JPA entity from a controller?
53. How do you handle validation errors and return a proper error response?
54. How do you handle exceptions globally in Spring Boot? `[REAL]` R4
55. Would `@ControllerAdvice` catch an exception thrown in a servlet filter?
56. How does JWT work? What's inside a token? `[REAL]` R1
57. Is a JWT encrypted? What stops someone tampering with it? `[REAL]` R1
58. Walk me through the complete request flow from login to controller. `[REAL]` R1
59. How do you log a user out with a stateless token?
60. Should refresh-token logic live in the frontend or the backend? `[REAL]` R1

**Design question:** design the Login/SignUp/Profile APIs — endpoints, DTOs, DB tables, auth. `[REAL]` R10

---

## Round 5 — Microservices (Q61–72)

61. Explain microservices. When would you *not* use them? `[REAL]` R3,R9
62. Explain microservices to an 8-year-old. `[REAL]` R9
63. How do your services communicate? How do you decide sync vs async? `[REAL]` R4
64. What is RestTemplate? Why would you use Feign instead? `[REAL]` R4
65. How does one service find another?
66. What is a circuit breaker? What are its three states?
67. Service B is down. Walk me through exactly what happens in Service A.
68. Where do retry, timeout and circuit breaker sit relative to each other?
69. How do transactions work across services? What is Saga? `[REAL]` R3
70. What is CQRS? `[REAL]` R3
71. What if your DB commits but the Kafka publish fails?
72. How do you debug a request that spans four services?

**If Kafka is on your resume:** how is ordering guaranteed · what happens if a consumer fails midway · Kafka vs RabbitMQ · what is consumer lag.
**If Redis is on your resume:** cache-aside vs write-through · how do you invalidate · what happens if Redis goes down.

---

## Round 6 — DSA (Q73–80)

*I'll pick 2–3 and expect brute force → optimal → code → dry run → complexity → edge cases.*

73. Find the second largest element in an array. Now the third. `[REAL]` R2,R9
74. Remove duplicates from a sorted array in place, return the new length. `[REAL]` R3
75. Find a subarray with a given sum. What changes if there are negatives? `[REAL]` R3
76. First repeating character in a string. Then first non-repeating. `[REAL]` R12
77. Check if parentheses are balanced. `[REAL]` R14
78. Find the Nth node from the end of a linked list in one pass. `[REAL]` R9
79. Longest substring without repeating characters. `[REAL]`
80. Fibonacci — recursive and iterative. Compare the complexity. `[REAL]` R9

**Backup pool:** print missing numbers in a range `[REAL]` R12 · find duplicates `[REAL]` R14 · implement a queue with an array `[REAL]` R14 · Kth largest · reverse a linked list · Kadane's · binary search first occurrence.

---

## Round 7 — Project (Q81–88)

81. Explain your project. `[REAL]` R1,R4,R9,R11
82. Explain the architecture — draw it if you can. `[REAL]` R9
83. What exactly did *you* build? `[REAL]` R4
84. Pick one API and walk me through it end-to-end. `[REAL]` R10
85. Explain the authentication layer in your project. `[REAL]` R1
86. How did you integrate a third-party API? `[REAL]` R1
87. Tell me about the hardest bug you've fixed.
88. What would you improve about the system if you could?

**Follow-ups I will ask:** how many users/requests · why that technology · what did you personally decide · how do you test it · how do you deploy it · what monitoring do you have.

---

## Round 8 — Scenario-Based (Q89–96)

89. Your API suddenly takes 5 seconds instead of 200 ms. How do you debug it? `[REAL]` R15
90. Your connection pool is exhausted. What are the possible causes? `[REAL]` R16
91. One microservice is down. What happens to the rest of the system?
92. Your API is receiving duplicate requests. How do you handle it? `[REAL]` R16
93. A JWT is valid but the user still gets 403. What do you check?
94. A query is slow. How do you optimise it? `[REAL]` R16
95. Memory usage keeps climbing over days. How do you investigate? `[REAL]` R16
96. Two users update the same record at the same time. What happens? `[REAL]` R9

**Bonus:** the service crashes under load but CPU is low `[REAL]` R16 · `@Transactional` is there but rollback isn't happening `[REAL]` R16 · it's fast locally and slow only in production `[REAL]` R16 · how would you handle 10× traffic.

---

## Round 9 — HR & Behavioural (Q97–100 + the standard set)

97. Why are you looking to switch? `[REAL]` R9-style
98. Tell me about a time you disagreed with your team. `[REAL]` R9 asked this
99. What are your strengths and weaknesses? `[REAL]` R9 asked for three of each
100. Where do you see yourself in five years? `[REAL]` R9

**Also standard:** walk me through your resume · why this company `[REAL]` R9 · what makes a good team member `[REAL]` R9 · a time you failed · how do you handle a tight deadline · notice period and expectations · do you have questions for us.

### The two that decide the round

**"Why are you switching?"** — Never criticise your current employer. Frame it forward:
> "I've learned a lot in my current role, particularly [specific]. What I'm looking for now is [specific: more backend ownership / distributed systems exposure / a stronger engineering culture], and this role looked like a direct fit because [specific thing about the JD]."

**"Do you have questions for us?"** — Saying "no" reads as disinterest. Have four ready:
- What does the team's tech stack look like day to day, and what's the biggest technical challenge right now?
- How is work split between feature work and platform/tech debt?
- What does the deployment and on-call process look like?
- What would a successful first six months in this role look like?

**On weaknesses:** name a real one with a real mitigation. *"I tend to go deep on a problem before asking for help — I've started timeboxing to 45 minutes before raising it in standup"* works. *"I'm a perfectionist"* does not.

---

## Scoring rubric I'll use

| Score | Meaning |
|---|---|
| **9–10** | Correct, structured, with a real example and a trade-off. Anticipated the follow-up |
| **7–8** | Correct and clear, but shallow — no example or no trade-off |
| **5–6** | Broadly right with a factual error, or rambling |
| **3–4** | Recognises the topic, can't explain it |
| **0–2** | Wrong, or a confident bluff |

**Bluffing is scored below "I don't know."** In a real interview, a confident wrong answer makes everything else you said suspect; an honest limit costs one question. I'll grade it that way so you build the right instinct.

---

## Suggested mock schedule

| When | Rounds | Goal |
|---|---|---|
| **Day 14** | Round 1 only | Baseline. Expect it to go badly — that's information, not failure |
| **Day 21** | Rounds 2, 3 | After Spring + SQL/JPA |
| **Day 28** | Rounds 1, 2, 3 | Full technical sweep, timed |
| **Day 30** | Rounds 4–9 | Everything else, plus project and scenarios |
| **Night before any real interview** | Round 7 only | Your project. Nothing else — cramming new material the night before hurts more than it helps |
