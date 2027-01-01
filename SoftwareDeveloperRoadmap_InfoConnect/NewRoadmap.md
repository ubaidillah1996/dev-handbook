# Roadmap Baru: Backend Engineer (Java / Enterprise) — Untuk Apply Company

Gabungan roadmap asal + requirement job ad. Setiap item ada kaitan dengan requirement.

---

## Fasa 0: Foundation

**Bahasa utama: Java**
- Core Java syntax, types, control flow
- OOP: class, object, inheritance, polymorphism, encapsulation, abstraction
- Abstract class vs interface
- `final`, `final` method, `final` vs `finally`
- Overloading, reflection API

**Asas wajib (semua bahasa):**
- HTTP — methods, status codes, headers, safe vs idempotent
- SQL — SELECT, JOIN, GROUP BY, INDEX, EXPLAIN
- Git — commit, branch, merge, blame, bisect
- Command line — bash, curl, ssh
- CS fundamentals — OS (process, thread, memory), DBMS (ACID, isolation), networking (TCP/IP, HTTP)

**Kaitan job ad:** Java (required), Object-oriented Programming (required), Web services foundation.

---

## Fasa 1: Java OOP & Collections (Required)

- Collections: ArrayList vs LinkedList, List vs Set
- `equals`/`hashCode` contract, mutating field dalam hashCode
- Ordered Set: LinkedHashSet, TreeSet, SequencedSet
- Immutable class — final fields, no setters, defensive copy, `record`
- Generic, exception handling
- Java 21 features yang relevan

**Kaitan job ad:** Object-oriented Programming (required).

---

## Fasa 2: Java Concurrency (Required)

- `synchronized`, `ReentrantLock`, atomics
- Concurrent collections, executors
- `@Transactional` untuk transfer/operasi kritikal
- Singleton — definisi, thread safety
- Spring default bean scope singleton

**Kaitan job ad:** Java (required), dynamic environment, multiple tasks.

---

## Fasa 3: Web Application Development (Required)

- HTML, CSS, JavaScript asas
- JavaScript/TypeScript: DOM, events, fetch, async/await
- Frontend framework asas (React atau setara) — untuk faham web app end-to-end
- Form, validation, session/cookie di browser
- CORS, credentials, same-origin

**Kaitan job ad:** JavaScript (required), Web Application development (required).

---

## Fasa 4: Web Services (Required)

**REST (moden):**
- Resource modeling, HTTP verbs, status codes
- Idempotency key
- Optimistic concurrency — ETag, If-Match, version column
- Versioning, deprecation
- Error format — RFC 9457 Problem Details, jangan leak stack trace
- Pagination — offset vs keyset, cap limit, stable sort dengan tiebreaker
- Filtering/sorting — whitelist columns, validate dengan schema

**SOAP/WSDL/XML (legacy enterprise):**
- SOAP envelope, header, body
- WSDL — service contract
- XML schema, XSD asas
- Bila SOAP vs REST
- Integrasi legacy Java

**Kaitan job ad:** Web services (required), Web Application development (required).

---

## Fasa 5: Database (PostgreSQL / SQL)

- Schema design — normalization, foreign keys, constraints (PK, FK, NOT NULL, UNIQUE, CHECK)
- Indexes — B-tree, composite order, functional index, bila index tak help
- Query performance — `EXPLAIN ANALYZE`, `pg_stat_statements`, `Rows Removed by Filter`
- N+1 problem — JOIN, IN clause, eager loading, assert query count dalam test
- Transactions — ACID, commit per unit of work, bulk insert
- Isolation levels — READ COMMITTED, REPEATABLE READ, SERIALIZABLE, retry on 40001
- Locking — optimistic vs pessimistic vs atomic update
- MVCC — readers tak block writers, table bloat, `idle in transaction`
- Connections — max_connections, pool budget, PgBouncer
- Read replicas — read-your-writes problem, lag monitoring
- Migrations — Alembic/Flyway, separate command, NOT NULL pada table besar
- View vs materialized view
- UNION vs UNION ALL
- Add NOT NULL column pada table besar — multi-stage

**Kaitan job ad:** Backend fundamentals, web application development.

---

## Fasa 6: Hibernate / JPA (Advantage + Spring ecosystem)

- JPA = specification, Hibernate = implementation
- EntityManager — provider, JDBC driver, DataSource
- Lazy vs Eager, LazyInitializationException
- Fetch strategies: select, join, subselect, batch
- OneToMany Set vs List — MultipleBagFetchException, `@OrderColumn`
- N+1 + fix: JOIN FETCH, Entity Graph, batch fetching, DTO projection
- Query: JPQL, HQL, `@Query`, named queries
- Criteria API — runtime query, type-safe
- Entity class tak boleh `final` (proxy subclassing)
- `show_sql` hanya test/demo

**Kaitan job ad:** Hibernate (advantage), Web services, Java.

---

## Fasa 7: Spring Boot (Required/Expected)

- Dependency injection — container cipta objek
- Multiple implementations — `@Primary` / `@Qualifier`
- Spring Boot vs plain Spring — auto-config, starters, embedded server, profiles, Actuator
- HTTP clients: RestTemplate (deprecated), RestClient (modern blocking), WebClient (non-blocking)
- REST endpoint layers: controller, DTO, validation, service, repository, exception
- Custom annotation + `@Aspect` + `@Around` untuk logging
- `@Scheduled` + cron — multi-instance duplicate handling
- Profiles, Spring Cloud — Config Server, OpenFeign, Circuit Breaker, Eureka
- Transactions & propagation: REQUIRED, REQUIRES_NEW
- Self-invocation trap
- Ubah scope: pindah annotation, ubah propagation, `TransactionTemplate`

**Kaitan job ad:** Java (required), Web services, enterprise environment.

---

## Fasa 8: Java Legacy Frameworks (Advantage)

**Struts:**
- Konsep: MVC framework Java legacy
- Action, form bean, struts-config
- Bila masih digunakan, risiko

**Velocity:**
- Template engine Java legacy
- VTL syntax asas
- Kegunaan dalam Java web lama

**Kaitan job ad:** Struts, Velocity (advantage).

---

## Fasa 9: Security & Data Masking

**Security (required foundation):**
- JWT vs session — HttpOnly cookie vs localStorage
- Password storage — Argon2id / bcrypt / scrypt, bukan SHA-256
- OWASP API Top 10 — IDOR, broken auth, mass assignment, rate limit, SSRF, misconfiguration
- SQL injection — parameterized queries, allowlist ORDER BY
- SSRF — reject private/loopback, DNS rebinding, redirects
- CORS — short allowlist, jangan `*` + credentials
- Secrets — secret manager, rotation tanpa downtime

**Data Masking (advantage):**
- Konsep masking PII
- Masking dalam log, response, database
- Static vs dynamic masking
- Tool/konsep biasa dalam Java enterprise

**Kaitan job ad:** Web application development, Data Masking (advantage), security fundamentals.

---

## Fasa 10: .NET / iOS / Flutter (Alternative Stack)

**.NET (required alternatif):**
- Konsep asas .NET / ASP.NET Core
- Persamaan dengan Java/Spring — DI, middleware, ORM
- Tahu beza utama

**iOS (required alternatif):**
- Konsep asas iOS development
- Kenapa relevan dalam konteks company

**Flutter (advantage):**
- Konsep Flutter
- Bila guna

**Nota:** Job ad guna garis miring "Java, .NET / iOS / JavaScript" — maksudnya salah satu. Fokus **Java**, kenal yang lain pada tahap konsep.

**Kaitan job ad:** .NET, iOS, JavaScript, Flutter.

---

## Fasa 11: Testing, Docker, CI/CD (Production)

**Testing:**
- Unit test — pure logic
- Integration test — real database
- E2E — critical paths
- Failure paths — bad input, missing auth, wrong owner, 409/412
- Mock external APIs — CI tak perlu real key

**Docker:**
- Dockerfile — base image, layer cache, non-root, exec-form CMD
- `.dockerignore`
- Migrations separate
- Docker Compose

**CI/CD:**
- GitHub Actions / GitLab CI
- Service container PostgreSQL
- Health check, migration, test
- Staged rollouts

**Kaitan job ad:** Dynamic environment, results oriented, minimal supervision.

---

## Fasa 12: Observability & Reliability

- Logging — jangan log token/password, mask personal data
- Metrics — Prometheus (rate, latency, error rate, CPU, memory)
- Dashboards — Grafana
- Tracing — OpenTelemetry
- Alerting — before customer notice
- Timeouts — setiap network call
- Retry — transient only, idempotent only, backoff + jitter
- Circuit breaker
- Bulkhead
- Load shedding
- Health checks — liveness vs readiness
- Graceful shutdown — SIGTERM, fail readiness, finish in-flight
- Idempotency — queue workers, at-least-once, DLQ

**Kaitan job ad:** Dynamic environment, minimal supervision, analytical & problem-solving.

---

## Fasa 13: Caching & Queues

- Cache-aside — read cache, miss → DB → fill cache; write → DB + delete key
- Stale cache — TTL + invalidation, race, versioned keys
- HTTP caching — Cache-Control, ETag, Vary, private/no-store
- Queues — SQS/RabbitMQ/Kafka, worker crash, visibility timeout, poison message
- Scheduled jobs — distributed lock, unique job key

**Kaitan job ad:** Web application development, backend fundamentals.

---

## Fasa 14: DSA (Filter)

**9 topik utama:**
1. Arrays & hashing
2. Two pointers
3. Sliding window
4. Linked list
5. Binary search
6. Stacks
7. Trees
8. Heaps & priority queues
9. Graphs

**Tambahan:**
- Topological sort, Union-Find, Backtracking, Heaps (median, top K), String (palindrome, zigzag)

**Kaitan job ad:** Analytical & problem-solving.

---

## Fasa 15: System Design & Performance

**Building blocks:**
- Edge — DNS, CDN, WAF, TLS
- Load balancer / gateway
- App — stateless, replicated
- Database — primary + read replicas
- Cache — Redis
- Queue — SQS, RabbitMQ, Kafka
- Search — Elasticsearch / Postgres full text
- Object storage — S3
- Identity — Keycloak, Auth0, Cognito
- CI/CD, Observability, IaC

**System design questions:**
- URL shortener, webhook delivery, batch email 2M users, order flow, code review exercise

**Performance:**
- Load testing — k6
- Profiling — cProfile, py-spy, EXPLAIN ANALYZE, pg_stat_statements
- Before/after — same seed data, three runs median, one change

**Kaitan job ad:** Analytical, results oriented, dynamic environment.

---

## Fasa 16: Soft Skills (Required)

- Komunikasi English — written: email, dokumentasi, README; oral: jawab interview lisan, explain decision
- Interpersonal — kerja dengan team, terima feedback
- Independence — handle multiple tasks tanpa supervision
- Results oriented — deliver dalam timeline
- Analytical & problem-solving — bukti melalui debugging, system design, code review

**Kaitan job ad:** Communication English, interpersonal, independence, results oriented, minimal supervision.

---

## Fasa 17: Project & Proof of Work

- 2–3 projek Java/Spring Boot yang selesaikan masalah real
- Deployed, ada link boleh klik
- README — problem, architecture, trade-off
- Tests — unit + integration
- CI/CD — GitHub Actions pass
- Observability — logs, metrics, alerts
- Docker — runnable
- Boleh tunjuk Java OOP, Hibernate, Spring Boot, REST/SOAP dalam projek

**Kaitan job ad:** Semua technical requirements + analytical/result oriented.

---

## Fasa 18: Interview Prep Java/Spring Boot

- Core Java — abstract vs interface, multiple inheritance, final/finally/finalize, overloading, reflection
- Collections — List vs Set, equals/hashCode, immutable, record
- Concurrency — synchronized, ReentrantLock, atomics, executors, @Transactional, singleton
- JPA/Hibernate — EntityManager, lazy/eager, fetch strategies, N+1, JPQL, Criteria API, final entity
- Transactions — optimistic vs pessimistic, propagation, self-invocation, rollback rules
- Spring Boot — DI, multiple implementations, Spring Boot vs Spring, HTTP clients, REST layers, Aspect, @Scheduled, profiles, Spring Cloud
- SQL — constraints, query performance, indexes, views, materialized view, UNION vs UNION ALL, add NOT NULL column
- REST — verbs, status codes, JWT
- Memory leaks — heap dump, MAT
- Live coding — override abstract method, pandangan tentang kod AI

**Struktur jawapan:**
1. Clarify
2. High-level approach
3. Trade-off
4. Implementation
5. Complexity
6. Edge cases

**Kaitan job ad:** Semua technical requirements + communication English oral.

---

## Fasa 19: Job Application

- Apply via referral / direct hiring manager, bukan hanya portal HR
- Tailor resume — tunjuk Java, Spring Boot, Hibernate, REST/SOAP, OOP
- Frame portfolio sebagai bukti skill
- Sediakan jawapan untuk degree/experience — tunjuk *training + hands-on project* sebagai *practical experience*
- Track applications
- Interview loop: recruiter screen → coding → technical → system design → behavioral

**Kaitan job ad:** Semua requirement + degree/experience gate.

---

## Ringkasan Perbandingan: Apa Roadmap Baru Cover Berbanding Job Ad

| Requirement Job Ad | Fasa |
|---|---|
| Bachelor's Degree CS/IT or equivalent | Fasa 19 (frame kelayakan via training + portfolio; roadmap tak cover pendidikan formal) |
| 1 year working experience | Fasa 17 (projects), Fasa 19 (frame practical experience) |
| Java | Fasa 0, 1, 2, 6, 7 |
| .NET | Fasa 10 (konsep) |
| iOS | Fasa 10 (konsep) |
| JavaScript | Fasa 3 |
| Web Application development | Fasa 3, 5, 7 |
| Object-oriented Programming | Fasa 0, 1 |
| Web services | Fasa 4 (REST + SOAP/WSDL/XML) |
| Struts | Fasa 8 |
| Hibernate | Fasa 6 |
| Velocity | Fasa 8 |
| Flutter | Fasa 10 (konsep) |
| Data Masking | Fasa 9 |
| English communication | Fasa 16 |
| Interpersonal | Fasa 16 |
| Independence, multiple tasks | Fasa 16 |
| Analytical, problem-solving | Fasa 14, 15, 16 |
| Results oriented, timeline | Fasa 16, 17, 19 |
| Dynamic, minimal supervision | Fasa 16 |

---

**Nota:** Roadmap asal dah cover SQL, testing, Docker, CI/CD, observability, reliability, caching, queues, DSA, system design, profiling — dikekalkan. Yang ditambah untuk job ad: Java OOP/Collections/Concurrency, Spring Boot, Hibernate/JPA, SOAP/WSDL/XML, Struts/Velocity, Data Masking, .NET/iOS/Flutter (konsep), soft skills, degree/experience framing.