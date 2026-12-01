# StockPilot Backend

**Implementation status:** Not started yet.

This directory is reserved for the StockPilot backend services:
- **Core application (modular monolith):** Django + Django REST Framework owning identity/tenant isolation, master data, immutable inventory movement ledger, procurement/purchase orders, imports, and transactional outbox.
- **Intelligence boundary (selective service):** FastAPI for deterministic, versioned, explainable demand forecasting, supplier lead-time estimation, reorder calculation, and capacity feasibility endpoints.
- **Data & async infrastructure:** PostgreSQL (system of record) and Celery + Redis (asynchronous jobs and caching).

Do not scaffold or generate application code here until discovery, specification approval, and Milestone M3 (Engineering foundation) are authorized.

## Authoritative references

- Foundation decisions: [`../docs/01-product/FOUNDATION_DECISIONS.md`](../docs/01-product/FOUNDATION_DECISIONS.md)
- System design & ADRs: [`../docs/03-architecture/SYSTEM_DESIGN.md`](../docs/03-architecture/SYSTEM_DESIGN.md), [`../docs/03-architecture/ARCHITECTURE_DECISIONS.md`](../docs/03-architecture/ARCHITECTURE_DECISIONS.md)
- Data model & security: [`../docs/03-architecture/DATA_MODEL.md`](../docs/03-architecture/DATA_MODEL.md), [`../docs/03-architecture/SECURITY_ARCHITECTURE.md`](../docs/03-architecture/SECURITY_ARCHITECTURE.md)
- API & event contracts: [`../docs/04-data-and-api/API_CONTRACTS.md`](../docs/04-data-and-api/API_CONTRACTS.md), [`../docs/04-data-and-api/EVENT_CATALOG.md`](../docs/04-data-and-api/EVENT_CATALOG.md)
- AI/ML & reorder specs: [`../docs/05-ai-ml/AI_ML_STRATEGY.md`](../docs/05-ai-ml/AI_ML_STRATEGY.md), [`../docs/05-ai-ml/REORDER_ENGINE_SPEC.md`](../docs/05-ai-ml/REORDER_ENGINE_SPEC.md)
