# Backend Ecosystem (how real systems are built)

> General overview from my own notes, not exact market data. Verify tool popularity with sources like the Stack Overflow Developer Survey and local job postings.
> Last reviewed: ____

## 1. One production request, end to end

```
User → DNS → CDN/WAF → Load balancer → App instances (several copies)
                                          ├→ Cache (Redis)
                                          ├→ Database (primary + read replicas)
                                          ├→ Queue → Workers (emails, reports, AI jobs)
                                          └→ Third-party APIs (payments, email, maps)
Everything emits: logs, metrics, traces → monitoring and alerts → on-call
```

- App servers are stateless and replicated, so any copy can die without users noticing.
- The database is the hardest part to scale: one primary for writes, plus read replicas.
- Slow or unreliable work leaves the request path and goes into a queue.
- A CDN and cache answer many requests before they reach application code.

## 2. Building blocks

| Block | Purpose | Typical choices |
|---|---|---|
| Edge | DNS, CDN, DDoS and bot protection, TLS | Cloudflare, CloudFront, Akamai |
| Load balancer / gateway | Spread traffic, health checks, edge auth and rate limits | Nginx, HAProxy, AWS ALB, Envoy, Kong |
| Application | Business logic | See section 4 |
| Primary datastore | Source of truth | PostgreSQL, MySQL, SQL Server, Oracle |
| Cache | Speed, shield the database | Redis, Memcached |
| Search | Full-text and analytics-style queries | Elasticsearch/OpenSearch, Postgres full text |
| Object storage | Files, images, backups | S3 and equivalents |
| Queue / event bus | Decoupling, retries, buffering | SQS, RabbitMQ, Kafka, Redis-based queues |
| Document / key-value stores | Specific access patterns, huge scale | MongoDB, DynamoDB, Cassandra |
| Data platform | Analytics, reporting, ML | BigQuery, Snowflake, Redshift, pipelines |
| Identity | Login and access | In-house auth, Keycloak, Auth0, Cognito, Okta |
| Secrets and config | Keys and settings | Cloud secret managers, Vault |
| CI/CD | Build, test, deploy | GitHub Actions, GitLab CI, Jenkins, Argo CD |
| Runtime platform | Where code runs | VMs, containers, Kubernetes, serverless, managed platforms |
| Infrastructure as code | Reproducible infrastructure | Terraform, CloudFormation, Pulumi |
| Observability | Know what is happening | Prometheus, Grafana, Datadog, ELK, OpenTelemetry, Sentry |

## 3. How it changes with company size

| Stage | Typical shape |
|---|---|
| Early startup (1 to 10 engineers) | One monolith, one relational database, a managed platform or few cloud services. Speed beats elegance. Often no Kubernetes |
| Growing company (10 to 100) | Mostly a monolith, plus Redis, a queue, CI/CD, containers, monitoring, read replicas. A few services split out where it hurts |
| Large company | Many services owned by different teams, platform and SRE teams, service meshes, event streaming, formal on-call and incident processes |
| Enterprise, banks, government | Java or .NET dominate, older systems (mainframes, Oracle, SOAP, batch jobs), heavy security and audit rules, slow change |

Microservices answer **organizational** scale (many teams deploying independently). They are not a default. Many successful companies run large monoliths.

## 4. Language and framework ecosystems

| Ecosystem | Where it is commonly seen |
|---|---|
| Java / Kotlin (Spring Boot) | Banks, enterprises, large e-commerce, telecoms |
| C# (.NET) | Enterprises, Microsoft-centered companies, finance |
| JavaScript / TypeScript (Node, NestJS, Express, Fastify) | Startups, full-stack teams, API layers for web and mobile |
| Python (FastAPI, Django, Flask) | Startups, data and ML-heavy products, internal tools |
| Go | Infrastructure, high-throughput services, cloud tooling |
| PHP (Laravel, Symfony) | A large share of the web, agencies, e-commerce |
| Ruby (Rails) | Mature startups and products from the 2010s |
| Rust, Elixir, others | Specialized performance or concurrency niches |

What carries between ecosystems: SQL, HTTP, auth, caching, queues, testing, deployment, debugging.

## 5. Who does what

| Role | Focus |
|---|---|
| Backend engineer | Features, APIs, data models, performance |
| Frontend / full-stack | UI plus the API it needs |
| DevOps / platform | Pipelines, infrastructure, developer tooling |
| SRE | Reliability, SLOs, incident response |
| DBA / data engineer | Database health, pipelines, analytics |
| Security | Reviews, threat modeling, vulnerability handling |
| QA / SDET | Test strategy and automation |

In small companies one person covers several roles.

## 6. What the work is actually like

- Most work is changing existing systems: reading code you did not write, debugging, making safe changes.
- Databases outlive almost everything else, so schema changes and data migrations need care.
- Boring technology is common on purpose (PostgreSQL, MySQL, Redis, Nginx).
- Reliability work is a large share: on-call, incident reviews, alerts, dashboards.
- Third-party integrations (payments, identity, messaging) are daily reality, and so are their outages.
- Process matters: code review, tests, staged rollouts, feature flags, rollback plans.

## 7. Common misconceptions

- "Real systems use Kubernetes and microservices everywhere." Many do not.
- "You must know every tool." Teams use a small stack and know it deeply.
- "NoSQL replaced relational databases." Relational databases are still the default for most business data.
- "Scale is the main problem." For most products, correctness, maintainability, and delivery speed matter more.

## 8. Sources to verify

- Stack Overflow Developer Survey (latest year)
- Job postings in my target market (note which languages and tools appear)
- Engineering blogs of companies at different sizes
- Official docs for each tool before relying on a claim here

## 9. In my own words

(Rewrite sections 1 to 3 here without looking, then compare.)