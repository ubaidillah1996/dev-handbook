## TESTING 

1. UNIT - pure logic (scoring, date functions) [ ]
2. INTEGRATION - TestClient + real PostgreSQL (bukan mock session) [ ]
3. E2E (end to end) - criticatl path sahaja [ ]
4. ROOLBACK-PER-TEST - "create_savepoint", "dependency_overrides" [ ]
5. TEST FAILURE PATHS - bad input, missing auth, wrong owner, 409/412 [ ]
6. MOCK EXTERNAL APIS - Gemini, Stripe - CI tak perlu real key [ ]
7. CHARACTERIZATION TESTS - sebelum refactor, save response, bandingkan selepas buat perubahan [ ]

## DOCKER 

1. DOCKERFILE - python:3.12-slim, requirements dulu (cache), non-root user, exec-form CMD [ ]
2. "--host 0.0.0.0" - dalam container [ ]
3. ".dockerignore" - exlclude ".env?, "venv", "__pycache__" [ ]
4. MIGRATIONS SEPARATE - bukan dalam app startup [ ]
5. DOCKER COMPOSE - local dev, service dependencies [ ]

## CI / CD 

1. GITHUB ACTIONS / GITLAB CI - service container (Postgres), health check, pip install, alembic, pytest [ ]
2. THRESHOLDS - K6 performance test plug into CI [ ]
3. STAGED ROLLOUTS - deploy ke small % dulu [ ]

## OBSERVABILITY 

1. LOGGING - jangan log token/passwork, mask personal data [ ]
2. METRICS - Prometheus (request rate, latency, error rate, CPU, memory) [ ]
3. DASHBOARDS - Grafana [ ]
4. TRACING - OpenTelemetry [ ]
5. ALERTING - before customer notice [ ]
6. ON-CALL - rotation, incident reviews [ ]

## RELIABILITY PATTERNS

1. TIMEOUTS - every network call, shrink down the chain [ ]
2. RETRY - transient only, idempotent only, backoff + jitter, retry at one layer [ ]
3. CIRCUIT BREAKER - stop calling failing dependency [ ]
4. BULKHEAD - separate pool per dependency [ ]
5. LOAD SHEDDING - 503 early bila satured [ ]
6. HEATLH CHECKS - liveness (process stuck?) vs readiness (can serve ?) [ ]
7. GRACEFUL SHUTDOWN - SIGTERM, fail readiness, finish in-flight [ ]
8. IDEMPOTENCY - queue workers, at-least-once delivery, DLQ [ ]

## CACHING & QUEUES

1. CACHE ASIDE - read cache, miss -> DB -> fill cahce; write -> DB + delete key [ ]
2. STALE CACHE - TTL + invalidation, race, versioaned keys [ ]
3. HTTP CACHING - Cache-Control, ETag, Vary, "private/no-store" [ ]
4. QUEUES - SQS/RABBITMQ/KAFKA, worker chars, visibility timeout, poison message [ ]
5. SCHEDULED JOBS - distributed lock, unique job key [ ]

