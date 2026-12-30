## INTERVIEW JAVA PREP - JAVA/SPRING BOOT SPECIFIC

# CORE JAVA 

1. Abstract class vs interface (state vs contract) [ ]
2. Multiple Inheritance - class tak support, interface support [ ]
3. 'final' vs 'finally' vs 'finalize' [ ]
4. 'final' method - tak boleh override [ ]
5. Overloading, reflection API [ ]

## COLLECTIONS 

1. ArrayList vs LinkedList [ ]
2. List vs Set - 'equals' / 'hashCode' contract [ ]
3. Mutating field dalam hashCode -> Corrupt set [ ]
4. Ordered Set -> LinkedHashSet, TreeSet, Java 21 sequencedSet [ ]
5. Immutable class - final fields, no setters, defensive copy, 'record' [ ]

## CONCURRENCY 

1. 'synchronized', 'ReentrantLock', atomics, concurrent collections, executors [ ]
2. '@Transactional' untuk transfer duit [ ]
3. Singleton - definisi, Spring default bean scope singleton (tapi tak semestinya thread-safe) [ ]

## JPA & HIBERNATE

1. JPA = specification, Hibernate = implementation; lain : EclipseLink, OpenJPA [ ]
2. EntityManager perlukan provider + JDBC driver + DataSource [ ]
3. Lazy vs Eager + LazyInitializationExecption [ ]
4. Fetch strategies: select, join, subselect, batch [ ]
5. OneToMany Set vs List - 'MultipleBagFetchException', '@OrderColumn' [ ]
6. N + 1 + fix : 'JOIN FECTH', Entity Graph, batch fetching, DTO projection [ ]
7. Define Queries : JPQL, HQL, '@Query', named queries [ ]
8. Criteria API - runtime query, type-safe [ ]
9. Entity class tak boleh 'final' (proxy subclassing) [ ]
10. 'show_sql' hanya test/demo

## TRANSACTION & LOCKING 

1. Optimistic (version column) vs Pessimistic ('FOR UPDATE') [ ]
2. Propagation : REQUIRED (default) , REQUIRES_NEW (audit log) [ ]
3. Transaction mula bila call dari bean lain ke public '@Transactional' via Spring proxy [ ]
4. Commit bila return; rollback bila unchecked exception [ ]
5. self-invocation trap [ ]
6. Ubah Scope : pindah annotaion, ubah propagation, 'TransactionTemplate' [ ]

## SPRING BOOT

1. Dependency Injection - container cipta objek [ ]
2. Multiple implementations - '@primary' / '@Qualifier' [ ]
3. Spring Boot vs plain Spring - auto-config, starters, embedded server, profiles, Actuator [ ]
4. HTTP clients : RestTemplate (deprecated), RestClient (modern blocking), WebClient (non-blocking) [ ]
5. REST endpoint layers: controller, DTO, validation, service, repository, exception [ ]
6. Custom annotation + '@Aspect' + '@Around' untuk logging [ ]
7. '@Scheduled' + cron - multi-instance akan jalan berulang -- hanlde duplicate [ ]
8. Profiles , Spring Cloud (Config server, OpenFeign, Circuit Breaker, Eureka) [ ]

## SQL & DATABASES

1. Constraints : PK, FK (defines relationship), NOT NULL, UNIQUE, CHECK [ ]
2. Query performance: measure first, EXPLAIN ANALYZE, index pada filter/join/sort, select, only needed, paginate, cache/materialized views [ ]
3. Tools slow query : pdf_stat_statement, log mean duration, EXPLAIN ANALYZE, full scans [ ]
4. Bila DB skip index : function pada column, implicit type conversion, composite first columnt tak filter, low selectivity, stale statistics [ ]
5. View - stored query, tak lebih laju, untuk reuse /security [ ]
6. Materialized view - simpan result, stale + refresh cost, 'REFRESH CONCURRENTLY' [ ]
7. UNION vs UNION ALL - UNION ALL lebih laju [ ]
8. Add not NULL column pada table besar - multi stage (add nullable -> backfill -> add constraint) [ ]

## REST APIS

1. HTTP VERBS : GET, POST, PUT (replace), PATCH (partial), DELETE [ ]
2. Status codes [ ]
3. JWT - header, payload, signature; stateless; jangan long-lived [ ]

## MEMORY LEAKS 

1. Pattern : memory membesar, okay selepas restart [ ]
2. Investigate : baca error, 'HeapDumpOnOutMemoryError, heap dump, Eclipse MAT [ ]

## LIVE CODING 

1. Override method dari abstract class [ ]
2. Pandangan tentang AI / Kod yang AI hasilkan [ ]




