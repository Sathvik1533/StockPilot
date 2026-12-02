# Architecture Decision Records (ADRs)

**Status:** Proposed decisions; accept after product/engineering review.

## ADR-001 — PostgreSQL is the system of record
**Decision:** Use PostgreSQL for canonical relational business data.  
**Context:** Products, suppliers, POs, PO lines, receipts, stock movements and tenants have relational integrity and transactional requirements.  
**Alternatives:** MongoDB, Cassandra, MySQL.  
**Consequences:** Strong constraints and transactions; schema and indexes require care. Flexible provider payloads can use JSONB.

## ADR-002 — Django owns core business workflows
**Decision:** Django + DRF is the primary application backend.  
**Context:** Authentication, admin, permissions, migrations and business transactions benefit from Django's integrated framework.  
**Consequences:** Django is schema migration owner for canonical tables.

## ADR-003 — FastAPI is a selective intelligence boundary
**Decision:** Use FastAPI for independently deployable compute APIs when needed, not as a second owner of core business data.  
**Consequences:** Typed contracts and resource isolation; network and deployment complexity must be justified.

## ADR-004 — Modular monolith before microservices
**Decision:** Keep domain modules in one deployable Django application initially.  
**Consequences:** Easier transactions and local development; maintain module boundaries to allow later extraction.

## ADR-005 — Celery + Redis for asynchronous work
**Decision:** Use Celery for imports, forecasting and notification tasks; Redis is broker/cache.  
**Consequences:** Add retry, monitoring and idempotency; Redis is not the durable source of truth.

## ADR-006 — Transactional outbox for post-commit events
**Decision:** Commit business changes and outbox event in one DB transaction; publish asynchronously.  
**Consequences:** At-least-once delivery; consumers must be idempotent.

## ADR-007 — Inventory movement ledger is canonical
**Decision:** Store stock changes as immutable movement records; balances are derived/maintained projections reconciled to ledger.  
**Consequences:** Strong auditability; corrections use reversing/adjustment movements, not silent history edits.

## ADR-008 — Human approval before purchase order
**Decision:** AI/ML can recommend, never autonomously approve or send a purchase order in MVP.  
**Consequences:** Lower automation but higher trust and safety.

## ADR-009 — PostgreSQL-first search
**Decision:** Use indexes, full-text and trigram matching initially.  
**Consequences:** Avoid extra search infrastructure until workload justifies it.

## ADR-010 — No general-purpose LLM in critical numeric path
**Decision:** Forecasting, reorder quantities, capacity and stock posting use deterministic/statistical/optimization code.  
**Consequences:** Explainable outputs; LLM may help with document extraction or natural-language explanation under validation.

## ADR-011 — Next.js frontend with a coherent component system
**Decision:** Next.js + TypeScript + Tailwind + shadcn/ui; Motion and third-party component registries used selectively.  
**Consequences:** Strong ecosystem; dependency/license and bundle review required.

## ADR-012 — 3D is an operational visualization, not decoration
**Decision:** Use React Three Fiber/Three.js for a warehouse visualization only where the underlying layout/capacity data supports it; always provide 2D alternative.  
**Consequences:** Premium differentiation with additional performance/accessibility burden.

## ADR-013 — Hybrid automation strategy (custom code + optional low-code)
**Decision:** Keep all critical business rules, inventory/order invariants, permissions, transactions, idempotency, and concurrency control in custom Django/Python services. Evaluate `n8n` only as an optional low-code orchestrator for non-critical external workflows, and never rely on no-code tools for core invariants.  
**Alternatives:** Pure custom code everywhere; no-code-first workflow builder; mandatory external workflow engine from Day 1.  
**Consequences:** Core correctness stays deterministic, testable, and provider-independent; `n8n` is introduced only when an actual external integration workflow justifies it.

## ADR-014 — Separate public marketing website and operational SaaS application
**Decision:** Maintain distinct product experiences for the public marketing site (Next.js + selective Three.js/R3F hero + lightweight CSS/GSAP storytelling) and the operational SaaS application (fast, accessible, responsive Next.js + shadcn/ui tables, forms, approvals, and exception queues without distracting 3D).  
**Consequences:** Storytelling does not slow down daily warehouse/procurement work; shared design tokens keep brand consistency while isolating bundle weight.
