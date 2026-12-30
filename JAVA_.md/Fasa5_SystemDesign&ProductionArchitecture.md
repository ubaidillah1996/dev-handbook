## BUILDING BLOCKS (DARI FILE 'REAL COMPANIES')

1. EDGE - DNS, CDN, WAF, TLS [ ]
2. LOAD BALANCER / GATEWAY - Nginx, ALB, Envoy, Kong [ ]
3. APP - stateless, replicated [ ]
4. DATABASE - primary + read replicas [ ]
5. CACHE - Redis [ ]
6. QUEUE - SQS, RabbitMQ, Kafka [ ]
7. SEARCH - Elasticsearch / Postgress full text [ ]
8. OBJECT STORAGE - S3 [ ]
9. IDENITY - Keycloak, Auth0, Cognito [ ]
10. CI/CD - Github Actions, Argo cd [ ]
11. OBERVABILITY - Prometheus, Grafana, Opentelemtry [ ]
12. IaC - Terraform [ ]

## SYSTEM DESIGN QUESTIONS 

1. URL SHORTENER - key generation, read path, caching, abuse [ ]
2. WEBHOOK DELIVERY - realiability, HMAC signing, retries, dedup [ ]
3. BATCH EMAIL 2M USERS - resumable, unique contstraint, throttle, kill switch [ ]
4. ORDER FLOW - reverse proxy -> app -> auth -> DB -> cache -> queue -> workers [ ]
5. CODE REVIEW EXERCISE - spot bugs dalam handler (transaction, race, validation, idempotency) [ ]

## REAL COMPANY PATTERNS 

1. MONOTLITH DULU - microservices hanya bila orgranization scale [ ]
2. BORING TECHNOLOGY - PostgreSQL, MySQL, Redis, Nginx [ ]
3. DATABASE HARDEST TO SCALE - one primary + read replicase [ ]
4. MOST JOB = CHANGING EXISTING SYSTEMS - baca code, debug, safe changes [ ]
5. REALIBITILY WORK - on-call, incidents, alerts [ ]
6. PROCESS MATTERS - code review, tests, staged rollouts, feature flags [ ]

