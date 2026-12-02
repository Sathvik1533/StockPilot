# MVP Boundaries

**ID:** SCOPE-001 | **Status:** Draft

## MVP must prove

1. A real MSME can onboard without an ERP migration.
2. A practical spreadsheet can be imported with understandable validation.
3. Stock balances can be trusted because movements are traceable.
4. Supplier lead-time evidence can be derived from purchase and receipt dates.
5. Reorder suggestions can combine demand, lead time and storage limits.
6. Users understand why the suggestion exists and retain approval control.
7. Purchase-order and receipt workflows are auditable and duplicate-safe.

## MVP modules

- Organization, users and roles.
- Product catalogue and UOM.
- Supplier directory and supplier-product mapping.
- Warehouse and basic capacity model.
- CSV/XLSX imports.
- Inventory ledger and balance view.
- Sales orders, availability checks, stock reservations and fulfilment.
- Purchase orders and partial goods receipt.
- Baseline demand forecast.
- Supplier lead-time statistics.
- Deterministic reorder calculation.
- Recommendation review and approval.
- Cross-cutting workflow automation, exception queue and audit trail.
- Basic dashboard and operational reports.
- Optional supplier communication pilot after Meta readiness.

## Explicitly deferred

- Multi-vertical configurable workflow engine.
- Advanced 3D warehouse twin with detailed CAD-like fidelity.
- Autonomous ordering.
- Driver GPS tracking.
- Full ERP/accounting functions.
- Cassandra/MongoDB/Kafka/Elasticsearch unless justified.
- RAG chatbot as a core interface.
- Advanced multi-echelon optimization.
- Perishable/expiry domain unless chosen vertical requires it.

## Release gates

- Gate 1: customer discovery and data samples.
- Gate 2: PRD and data model approved.
- Gate 3: inventory/procurement invariants tested.
- Gate 4: forecast and reorder engine evaluated against baseline.
- Gate 5: pilot UAT and security review.
