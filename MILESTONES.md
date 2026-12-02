# StockPilot Milestones

**Version:** 0.2.0  
**Status:** Baseline approved for product direction; detailed requirements still require customer validation.  
**Owner:** Product owner / project lead

Milestones are outcome-based. Dates are assigned only after capacity and pilot access are known.

## M0 — Product foundation confirmed
**Outcome:** A single agreed initial customer and product direction.
- [x] Initial vertical: textile and fabric wholesalers.
- [x] Primary customer: wholesalers and distributors.
- [x] Secondary future customer categories: manufacturers and retailers, not equal MVP priorities.
- [x] Backend direction: Django + DRF for core; FastAPI for intelligence.
- [x] Architecture: modular monolith, selectively extracted services.
- [x] WhatsApp first use case: supplier confirmations and delivery updates.
- [x] Build philosophy: own StockPilot domain/product logic; use selected open-source components.
- [ ] Confirm exact initial geography/cluster and pilot business profile.
- [ ] Validate assumptions with customer interviews and sample data.

**Exit:** Foundation decisions recorded in `docs/01-product/FOUNDATION_DECISIONS.md`; unresolved market assumptions remain visible.

## M1 — Discovery and PRD baseline
- Interview 5–10 target textile/fabric wholesalers or distributors.
- Map current stock, ordering, supplier follow-up and goods-receipt workflows.
- Collect permissioned/anonymized sample spreadsheets and documents.
- Validate buyer, pain frequency, willingness to pilot and data availability.
- Approve PRD v1.0 and MVP boundaries.

**Exit:** Evidence-backed problem statement, prioritized workflows, explicit exclusions and acceptance criteria.

## M2 — Architecture and UX baseline
- Approve system context/container diagrams.
- Approve data model and tenant strategy.
- Approve API contracts and event catalogue.
- Approve threat model and ADRs.
- Approve frontend information architecture, design tokens and key screen prototypes.

**Exit:** Architecture review passed; no unresolved ownership conflict across Django, FastAPI, workers and database.

## M3 — Engineering foundation
- Monorepo, Docker Compose, Next.js, Django/DRF, PostgreSQL and Redis.
- Authentication, organization membership, role permissions and tenant isolation.
- CI checks, environment separation, logging and health checks.

**Exit:** Clean environment setup; automated tests prove tenant boundaries; CI is green.

## M4 — Operational inventory and procurement
- Product, supplier, warehouse and unit-of-measure management.
- Inventory movement ledger and balance projection.
- Purchase orders, partial receipts and audit history.
- CSV/XLSX import staging and validation.

**Exit:** End-to-end stock and PO workflow passes concurrency, duplicate and reconciliation tests.

## M5 — Replenishment intelligence
- Data-quality profiling.
- Demand baseline and time-based backtesting.
- Supplier lead-time estimation.
- Deterministic reorder point and quantity calculation.
- Capacity feasibility and explanation.
- Recommendation approval workflow.

**Exit:** Recommendations are reproducible, explainable, compared to a baseline and suppressed when evidence is insufficient.

## M6 — Supplier communication pilot
- WhatsApp provider onboarding and policy review.
- Template/consent/contact workflow.
- Outbound PO communication and inbound confirmation/delivery updates.
- Signature verification, deduplication, retry and manual fallback.

**Exit:** Provider test and pilot workflow pass; failures do not lose or duplicate business transactions.

## M7 — Premium product experience
- Responsive Next.js application.
- Landing page and operational dashboard.
- Inventory, supplier, procurement, imports and intelligence screens.
- Simplified 3D warehouse view with 2D fallback.
- Accessibility, performance and browser testing.

**Exit:** Critical user journeys work on mobile and desktop; no 3D dependency for core tasks.

## M8 — Pilot readiness
- Security review and permission tests.
- Backup/restore drill.
- Observability and incident runbooks.
- UAT with pilot business.
- Baseline metrics and measurement plan.

**Exit:** `EXIT_CRITERIA.md` satisfied and pilot owner signs off.

See [`docs/09-delivery/IMPLEMENTATION_ROADMAP.md`](docs/09-delivery/IMPLEMENTATION_ROADMAP.md) for the vertical-slice build sequence.
