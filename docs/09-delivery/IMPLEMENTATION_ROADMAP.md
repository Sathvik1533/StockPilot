# Implementation Roadmap

**Duration:** Indicative; not a delivery commitment. Re-estimate after foundation decisions and data discovery.

## Recommended vertical-slice build sequence

1. Documentation reconciliation and decision approval *(Current)*.
2. Public website and clickable product concept.
3. Product Catalogue & Inventory Foundation (`create product -> opening stock -> view -> adjust -> history`).
4. Sales order and stock reservation vertical slice (`create order -> availability -> reserve -> fulfil -> dispatch -> history`).
5. Supplier and procurement foundation.
6. Supplier delivery capture and stock receipt automation (`capture -> extraction -> matching -> deterministic validation -> human review -> authorised receipt`).
7. Workflow Automation & Integration improvements.
8. Reports and reorder intelligence.
9. Demonstration, user feedback and iteration.

*(Conduct focused discovery alongside development without treating unvalidated assumptions as confirmed requirements.)*

## Original phase breakdown (retained reference)

## Phase 0 — Discovery and specification
- Confirm vertical, buyer, geography and initial workflow.
- Interview target businesses and review anonymized data.
- Finalize PRD, scope, architecture and data model.
- Create Figma direction and design tokens.

## Phase 1 — Engineering foundation
- Monorepo, Next.js, Django/DRF, PostgreSQL, Docker Compose.
- CI, environment configuration, auth and tenant isolation.
- Observability baseline and test fixtures.

## Phase 2 — Operational core
- Product, supplier, warehouse and UOM.
- Stock movement ledger and balances.
- Purchase orders and partial receipts.
- Audit trail and import staging.

## Phase 3 — Data and intelligence
- CSV/XLSX imports and quality report.
- Demand baseline and backtesting.
- Supplier lead-time estimation.
- Reorder calculation and capacity checks.
- Recommendation review/approval.

## Phase 4 — Integration
- Outbox and Celery reliability.
- Email and supplier WhatsApp pilot if ready.
- n8n non-critical workflows.

## Phase 5 — User experience
- Dashboard and operational pages.
- Responsive workflows.
- 2D/3D warehouse visualization.
- OCR assisted intake if data supports value.

## Phase 6 — Pilot hardening
- Security review, performance, restore drill.
- UAT, onboarding, support and runbooks.
- Measure baseline and outcomes.
