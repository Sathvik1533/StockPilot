# System Design

**ID:** ARCH-001 | **Status:** Proposed baseline  
**Related:** `ARCHITECTURE_DECISIONS.md`, `DATA_MODEL.md`, `API_CONTRACTS.md`, `EVENT_CATALOG.md`, `SECURITY_ARCHITECTURE.md`

## 1. Architectural approach

Start with a modular monolith plus background workers. Add FastAPI as a separately deployed intelligence API only when independent deployment, resource isolation or scaling justifies it. Avoid premature microservices.

## 2. Logical components

- Next.js web application: presentation and user interaction.
- Django + DRF: authentication integration, tenant authorization, canonical business workflows, inventory/procurement transactions, audit and API orchestration.
- PostgreSQL: system of record.
- Redis: cache, Celery broker and ephemeral coordination only.
- Celery workers: imports, forecast jobs, notifications, document processing and scheduled tasks.
- FastAPI intelligence service: stateless or versioned computational endpoints for forecasting, lead-time analysis, reorder calculation and simulations.
- Object storage: private uploads and generated documents.
- n8n: optional orchestration for non-critical external automations.
- External providers: WhatsApp Cloud API, email, weather/calendar sources, OCR/LLM providers where justified.

## 3. Request flow

1. Next.js calls Django API over HTTPS.
2. Django authenticates user and resolves authorized organization.
3. Django reads canonical business records.
4. Long-running work is queued through an outbox/Celery flow.
5. Worker prepares a versioned input snapshot and invokes the intelligence component.
6. Result is persisted with provenance, algorithm version and input references.
7. User reviews recommendation in Django-backed workflow.
8. Approved action is executed in a database transaction.
9. Outbox event triggers notifications and downstream work.

## 4. Service ownership

Django owns canonical business writes. FastAPI computes and returns validated results; it does not directly approve POs or post stock movements. Celery workers execute async tasks. n8n does not own business invariants.

## 5. Data stores

- PostgreSQL first.
- Redis for cache/queue, not durable business state.
- S3-compatible object storage for files.
- PostgreSQL full-text/trigram search initially.
- Consider OpenSearch only if measured search requirements exceed PostgreSQL capabilities.
- Consider pgvector only for a real semantic retrieval use case.
- MongoDB/Cassandra are not in baseline.
- No Kafka initially; outbox + Celery is sufficient for the expected first workload.

## 6. Reliability patterns

- ACID transactions for stock and procurement.
- Unique constraints and idempotency keys.
- Transactional outbox for reliable post-commit side effects.
- Retry with exponential backoff and jitter for transient failures.
- Dead-letter/failed-job handling and operator replay.
- Timeouts and circuit breakers for external providers.
- Graceful degradation: core stock and procurement remain usable if AI or WhatsApp is unavailable.
- Database backups and tested restore procedure.

## 7. Scaling path

1. Optimize queries, indexes, pagination and background work.
2. Add connection pooling and caching where measured.
3. Separate worker queues by workload and resource profile.
4. Add read replicas/materialized views if read load requires.
5. Extract intelligence service when its scaling/deployment profile differs.
6. Introduce search engine or event broker only with measured evidence and ADR.

## 8. Deployment topology

Local: Docker Compose with web, Django, FastAPI (optional), worker, scheduler, PostgreSQL, Redis and object-storage emulator.

Production target: containerized services behind HTTPS reverse proxy/load balancer; managed PostgreSQL; managed Redis; private object storage; secrets manager; CI/CD; logs/metrics/traces. AWS ECS Fargate, RDS, ElastiCache, S3, ECR, ALB and CloudWatch are candidate services, not a mandatory initial bill.

## 9. Key failure scenarios

- DB unavailable: fail closed for writes; surface retryable error.
- Redis unavailable: core synchronous workflows remain where possible; async operations are queued through durable outbox when DB is available.
- Forecast service unavailable: show last valid run and deterministic fallback where safe.
- WhatsApp unavailable: persist outbound intent and retry; never lose PO.
- Duplicate webhook: idempotency record prevents duplicate effect.
- Worker crash: task retries; operations are idempotent.
- Partial receipt: record received quantity and leave remaining PO quantity open.

## 10. Cross-cutting workflow automation & resilience

- **Shared infrastructure (no premature generic workflow engine):** Support workflow execution tracking (`workflow_execution_id`, status, trigger, retries, idempotency key) and a human **exception queue** (`pending review`, `failed`, `uncertain`, `mismatch`, `retry`, `escalate`, `resolve`) across inventory, procurement, orders, and integrations.
- **Adapter boundary:** External channels (spreadsheets, email, WhatsApp, OCR, ERPs) normalize data through explicit adapters before calling core Django business services.
- **AI-provider independence:** Wrap LLM/OCR calls behind a thin provider interface so models/providers can be swapped without rewriting core business logic; core inventory and order operations must keep working when AI or messaging providers are unavailable.

## 11. Extensibility & future-feature compatibility gate

Before introducing any new feature, module, or integration, assess:
1. Can it reuse an existing module/service without duplicating domain logic?
2. Does it require a new domain boundary or data owner?
3. Does it change API, event, or database contracts (and how is backward compatibility preserved)?
4. Does it affect tenant isolation, permissions, or approval authority?
5. What new failure modes, retries, observability (`request_id`, `workflow_execution_id`), and rollback paths does it introduce?
Prefer additive, backward-compatible changes and feature flags/controlled rollout where practical.
