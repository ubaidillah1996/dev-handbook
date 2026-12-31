## API DESIGN 

1. REST - resource modelling, HTTP verbs, status code [X]
2. Save VS idempotent - GET/PUT/DELETE idempotent; POST/PATCH tak [X]
3. Idempotency Key - untuk POST yang selamat untuk retry function (Stripe Pattern) [X]
4. Optimistic concurrency - Etag / if- Match / Version column [X]
5. Versioning - URL vs header, deprecation [ ]
6. Error - RFC 9547 Problem Details, jangan leak stack trace [ ]
7. Pagination - offset VS keyset, cap limit, stable sort dengan tiebreaker  [ ]
8. Filtering / Sorting - Whitelist columns, validate dengan schema [ ]
9. Long-running work - 202 Accepted + status URL + backrground worker [ ]

## DATABASE (POSTGRESQL -FOKUS UTAMA)

1. Schema Design - normalization, forgeign keys, constraints [ ]
2. Indexes - B tree, composite order, functional index, bila index tak tolong [ ]
3. Query performance - "EXPLAIN ANALYZE", "pg_stat-statements, "Raw Removed by filter [ ]
4. N+1 problem - JOIN, IN clause, eager loading, assert query count dalam test [ ]
5. Transactions - ACID, commmit per unit of work, bulk insert [ ]
6. Isolation Levels - READ COMMITTED (default), REPEATABLE READ, SERIALIZABLE, retry on 40001 [ ]
7. Locking - optimistic vs pessimistic vs atomic update [ ]
8. MVCC - readers tak block writers, table bloat, "idle in transactions" [ ]
9. Connections - max_connections, pool budget, PgBouncer [ ]
10. Read replicas - read-your-writes problem, log monitoring [ ]
11. Migrations - Alembic/Flyway, separate command, NOT NULL pada table besar [ ]

## AUTHENTICATION & SECURITY

1. JWT vs sesstion - trade-off, HttpOnly cookie vs localStorage [ ]
2. OAuth / OpenID Connect - asas [ ]
3. Password Storage - Argon2id / bcrypt (work factor >_ 10) scrypt - bukan SHA-256 [ ]
4. OWASP API Top 10 - IDOR, broken auth, mass assigment, rate limit, SSRF, misconfiguration [ ]
5. SQL injection - parameterized queries, allowlist untuk ORDER BY [ ]
6. SSRF - reject private/ loopback, DNS rebinding, redirects, address forms [ ]
7. CORS - short allowlist, jangan * + credentials [ ]
8. Secrets - secret manager, rotation tanpa downtime [ ]

## CONCURRENCY (UNTUK JAVA/SPRING)

1. "synchronized", "ReentrantLock", atomics, concurrent collections, executors [ ]
2. "@Transactional" - propagation (REQUIRED, REQUIRES_NEW), self-invocation trap [ ]
3. Singleton - definisi, thread safety [ ]

