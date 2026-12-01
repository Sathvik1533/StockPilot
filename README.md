# StockPilot

**Inventory and procurement decision-support SaaS for Indian MSMEs** — starting with textile and fabric wholesalers and distributors.

**Current status:** Documentation & engineering foundation (`v0.2.0` baseline) — **application implementation has not started yet.**

---

## What StockPilot Solves

StockPilot helps wholesale and distribution businesses decide **what to reorder, how much, and when**, while accounting for uncertain demand, variable supplier lead times, and physical warehouse storage constraints.

Key design guarantees:
- **Deterministic & explainable intelligence:** Reorder points, safety stock, lead-time estimates, and capacity checks are deterministic, versioned, and reproducible from stored inputs.
- **Human-in-the-loop safety:** AI/LLM components never autonomously post stock movements, approve purchase orders, or mutate canonical inventory. Human approval is required before any recommendation becomes a purchase order.
- **Audit-first inventory ledger:** Stock changes are recorded as immutable ledger movements, with balances reconciled as projections.

---

## Confirmed Technology Stack & Architecture

Per [`docs/01-product/FOUNDATION_DECISIONS.md`](./docs/01-product/FOUNDATION_DECISIONS.md) and [`docs/03-architecture/ARCHITECTURE_DECISIONS.md`](./docs/03-architecture/ARCHITECTURE_DECISIONS.md):

| Layer | Confirmed Choice | Ownership / Role |
|---|---|---|
| **Frontend** | Next.js + TypeScript + Tailwind CSS + shadcn/ui | Responsive UI, accessible components, selective Motion/UI enhancements, and lazy-loaded 3D warehouse view with 2D fallback |
| **Core Backend** | Django + Django REST Framework (Modular Monolith) | Tenant isolation, master data, immutable inventory ledger, procurement/POs, imports, and transactional outbox |
| **Intelligence** | FastAPI (selective compute boundary) | Stateless, versioned forecasting, lead-time estimation, reorder calculation, and capacity feasibility |
| **Database & Async** | PostgreSQL + Redis + Celery | PostgreSQL is the system of record; Redis + Celery handle caching and background jobs |
| **Messaging** | WhatsApp (supplier PO confirmations & delivery updates) | Verified webhooks, idempotency, retries, and manual fallback; optional n8n for non-critical external orchestration |

---

## Repository Structure

```text
StockPilot/
├── .github/                  # PR template, issue templates, and minimal CI workflow
├── backend/                  # Reserved for Django + DRF core and FastAPI intelligence
├── docs/                     # Authoritative product, architecture, API, AI/ML, design, ops, and delivery specs
├── frontend/                 # Reserved for Next.js + TypeScript web application
├── learning/                 # Reusable personal engineering learning system and practice sandboxes
├── references/               # Retained design reference (Premium_Frontend_Upgrade_Toolkit.docx)
├── AGENTS.md                 # Mandatory coding-agent and Git workflow rules
├── CHANGELOG.md              # Documentation and product change history
├── CONTRIBUTING.md           # GitHub Flow, Conventional Commits, and contribution rules
├── EXIT_CRITERIA.md          # Objective milestone completion gates
├── MILESTONES.md             # Outcome-based delivery roadmap (M0–M8)
├── SECURITY.md               # Vulnerability reporting and repository security hygiene
├── STATUS.md                 # Current project state, risks, and next actions
└── VERSIONS.md               # Documentation and software versioning policy
```

---

## Start Here (Source-of-Truth Documentation)

This repository is the authoritative working specification for human contributors and coding agents. A document is not approved merely because it exists — always check its status and decision labels.

1. [`docs/01-product/PRODUCT_VISION.md`](./docs/01-product/PRODUCT_VISION.md)
2. [`docs/01-product/PRD.md`](./docs/01-product/PRD.md)
3. [`docs/01-product/MVP_BOUNDARIES.md`](./docs/01-product/MVP_BOUNDARIES.md)
4. [`docs/02-market/MARKET_RESEARCH_PLAN.md`](./docs/02-market/MARKET_RESEARCH_PLAN.md)
5. [`docs/03-architecture/SYSTEM_DESIGN.md`](./docs/03-architecture/SYSTEM_DESIGN.md)
6. [`docs/03-architecture/ARCHITECTURE_DECISIONS.md`](./docs/03-architecture/ARCHITECTURE_DECISIONS.md)
7. [`docs/03-architecture/DATA_MODEL.md`](./docs/03-architecture/DATA_MODEL.md)
8. [`docs/05-ai-ml/AI_ML_STRATEGY.md`](./docs/05-ai-ml/AI_ML_STRATEGY.md)
9. [`docs/06-design-system/FRONTEND_DESIGN_STRATEGY.md`](./docs/06-design-system/FRONTEND_DESIGN_STRATEGY.md)
10. [`AGENTS.md`](./AGENTS.md) and [`STATUS.md`](./STATUS.md)

See [`docs/DOCUMENT_INDEX.md`](./docs/DOCUMENT_INDEX.md) for the complete cross-reference map.

### Source-of-Truth Precedence

- `PRD.md` defines product behaviour and scope.
- `SYSTEM_DESIGN.md` defines runtime boundaries and interactions.
- `DATA_MODEL.md` defines canonical data ownership and invariants.
- `API_CONTRACTS.md` defines externally visible API contracts.
- `AI_ML_STRATEGY.md`, `FORECASTING_SPEC.md`, and `REORDER_ENGINE_SPEC.md` define decision logic.
- `FRONTEND_DESIGN_STRATEGY.md` and `FRONTEND_PAGE_SPEC.md` define user experience.
- `ARCHITECTURE_DECISIONS.md` records accepted technical decisions and alternatives.
- `TRACEABILITY_MATRIX.md` links requirements to design, code areas, and tests.
- `STATUS.md` records current progress and unresolved questions.

If two documents conflict, do not guess — raise a decision issue, update the relevant ADR/spec, and update cross-references while keeping IDs stable.

### Included Design Reference

[`references/Premium_Frontend_Upgrade_Toolkit.docx`](./references/Premium_Frontend_Upgrade_Toolkit.docx) is the retained seven-page frontend guide. [`docs/06-design-system/FRONTEND_DESIGN_STRATEGY.md`](./docs/06-design-system/FRONTEND_DESIGN_STRATEGY.md) maps its recommendations into StockPilot-specific implementation rules.

---

## Contributing, Security & Versioning

- **Workflow:** Follows **GitHub Flow** (`main` + isolated `feature/`, `fix/`, `docs/`, `chore/` branches) and **Conventional Commits**. See [`CONTRIBUTING.md`](./CONTRIBUTING.md) and [`AGENTS.md`](./AGENTS.md).
- **Security:** Do not open public issues for security vulnerabilities. See [`SECURITY.md`](./SECURITY.md) for reporting instructions and secret-hygiene rules.
- **Versioning:** Uses semantic document and software versioning per [`VERSIONS.md`](./VERSIONS.md). Every meaningful scope or architecture change must update the affected document, [`CHANGELOG.md`](./CHANGELOG.md), [`STATUS.md`](./STATUS.md), relevant ADRs, and [`TRACEABILITY_MATRIX.md`](./docs/09-delivery/TRACEABILITY_MATRIX.md).

## License

No open-source license has been selected yet. All rights are currently reserved by the project owner pending a licensing decision.
