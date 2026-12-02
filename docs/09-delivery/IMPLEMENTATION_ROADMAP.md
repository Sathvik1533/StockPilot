# Implementation Roadmap

**Duration:** Indicative; not a delivery commitment. Re-estimate after foundation decisions and data discovery.

## Recommended vertical-slice build sequence

### Initial demonstrable product
1. Documentation reconciliation and decision approval *(Current)*.
2. **Public marketing website & clickable product concept** *(next demonstrable milestone; controlled scope, separate from operational SaaS)*.
3. **Slice 1 — Product Catalogue & Inventory Foundation** (`create fabric product -> opening stock -> view -> adjustment -> stock history`).

### MVP vertical slices (incremental)
4. **Slice 2 — Sales Orders & Stock Reservations** (`create customer order -> availability check -> transactional reserve -> fulfil -> dispatch -> stock history`; strictly incremental, not a full OMS in Slice 1).
5. **Slice 3 — Supplier & Procurement Foundation** (suppliers, PO lifecycle, partial goods receipts).
6. **Slice 4 — Supplier Delivery Capture & Stock Receipt Automation** (`capture -> extraction -> matching -> deterministic validation -> human review -> authorised receipt`).
7. **Cross-cutting Workflow Automation & Exception Queue improvements** (custom application services + justified background jobs first; `n8n` deferred until an actual external workflow justifies it).
8. **Reports & Reorder Intelligence** (baseline demand, lead-time stats, deterministic reorder + capacity checks).
9. **Demonstration, user feedback & iteration**.

### Later planned capabilities & validation-dependent items
- **Later planned:** Advanced 3D warehouse twin, optional `n8n` external orchestration, OCR/LLM enhancements where measured value exists, and `.NET`/SQL Server or ERP adapters (documented boundary only unless a specific pilot customer justifies one).
- **Requiring parallel customer validation:** Textile SKU/UOM roll-vs-meter rules, physical capacity units, WhatsApp provider/template adoption, and existing ERP/Tally workflows (treat as assumptions until verified with users).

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
