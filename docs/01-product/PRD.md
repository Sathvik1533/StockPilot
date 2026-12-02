# Product Requirements Document (PRD)

**ID:** PRD-001  
**Version:** 0.1.0  
**Status:** Draft — boundary-level; foundation pending  
**Related:** `PRODUCT_VISION.md`, `FOUNDATION_DECISIONS.md`, `MVP_BOUNDARIES.md`, `PERSONAS_AND_JOURNEYS.md`, `TRACEABILITY_MATRIX.md`

## 1. Summary

StockPilot is a multi-tenant SaaS application initially focused on textile and fabric wholesalers and distributors maintain an accurate inventory position and make better replenishment decisions. It ingests imperfect operational data, combines demand history, supplier lead-time observations and warehouse capacity constraints, then presents explainable reorder recommendations for human approval.

## 2. Problem statement

A business can have fragmented sales, stock, purchase and supplier data. A simple minimum-stock threshold often ignores actual supplier delays, demand changes, goods already on order, pack-size constraints and physical storage. This can cause avoidable stockouts or over-purchasing.

## 3. Goals

- Provide a reliable product, supplier, warehouse and inventory foundation.
- Import practical CSV/XLSX data with mapping, validation and error feedback.
- Represent stock movements and outstanding procurement correctly.
- Estimate demand and supplier lead-time behaviour when sufficient data exists.
- Calculate reorder recommendations with capacity and ordering constraints.
- Explain recommendations, confidence and data limitations.
- Allow a user to review, approve, reject or edit a recommendation.
- Create purchase orders and track supplier confirmation / delivery updates.
- Preserve auditability and tenant isolation.

## 4. Non-goals for initial MVP

- Full accounting, GST filing, invoicing or payroll suite.
- Replacement for Tally or a complete ERP.
- Autonomous purchasing or payments.
- Real-time GPS fleet/driver tracking.
- Universal support for every industry and product type.
- Fully autonomous LLM decisions.
- Blockchain, Cassandra, Kafka or multiple databases without proven need.
- Perishable/expiry/temperature management in the first vertical unless discovery makes it essential.
- Complex multi-echelon supply chain optimization.

## 5. Users and permissions

See `PERSONAS_AND_JOURNEYS.md` and `../03-architecture/SECURITY_ARCHITECTURE.md`. Initial roles: Owner/Admin, Procurement Manager, Inventory/Warehouse Operator, Read-only Analyst. Supplier contacts are external parties, not automatically tenant users.

## 6. Core workflows

1. Create organization and initial warehouse.
2. Import products and opening stock.
3. Import historical sales and purchase records.
4. Review data-quality report and resolve blocking errors.
5. Maintain suppliers, supplier-product mappings and lead-time observations.
6. Record stock receipts, issues, adjustments and returns.
7. View inventory position and exceptions.
8. Generate demand forecast when data suffices.
9. Calculate reorder recommendation using inventory position, lead-time demand, safety stock, order constraints and storage capacity.
10. Review explanation and assumptions.
11. Approve/edit/reject recommendation.
12. Create purchase order and communicate it to supplier.
13. Record supplier confirmation and expected delivery.
14. Receive full/partial delivery and reconcile actual stock.
15. Evaluate forecast and supplier performance over time.

## 7. Functional requirements

### Identity and tenant management
- FR-AUTH-001: A user can sign up/sign in securely.
- FR-TEN-001: A user can belong to an organization with a role.
- FR-TEN-002: Every business-data operation is scoped to an authorized organization.
- FR-TEN-003: Cross-tenant access is denied and tested.

### Master data
- FR-MST-001: Create, edit, archive products and categories.
- FR-MST-002: Define SKU, description, unit of measure and optional dimensions.
- FR-MST-003: Maintain suppliers and supplier-product relationships.
- FR-WH-001: Define warehouses and optional zones/locations/capacity.

### Inventory
- FR-INV-001: Record stock receipts, issues, adjustments and returns as movements.
- FR-INV-002: Maintain a derived on-hand balance reconciled to movement history.
- FR-INV-003: Track reserved, available, incoming and on-order quantities separately where supported.
- FR-INV-004: Prevent duplicate processing of the same receipt or external event.
- FR-INV-005: Support partial receipts and damaged/rejected quantities.
- FR-INV-006: Apply unit conversions only through explicit, validated conversion rules.

### Data ingestion
- FR-DATA-001: Import CSV/XLSX using a mapping and preview step.
- FR-DATA-002: Validate required fields, data types, units, duplicates and organization scope.
- FR-DATA-003: Show row-level errors and allow correction/re-upload.
- FR-DATA-004: Preserve import batch, source file metadata and processing status.
- FR-DATA-005: Support manual entry for businesses without usable historical files.
- FR-DATA-006: OCR extraction is a later assisted workflow; extracted values require review before posting.

### Forecast and reorder
- FR-AI-001: Forecast only when minimum data-quality and history requirements are met.
- FR-AI-002: Provide baseline forecast and a model comparison.
- FR-AI-003: Estimate supplier lead-time distribution from actual order/receipt observations.
- FR-AI-004: Calculate reorder point and quantity using deterministic, versioned business logic.
- FR-AI-005: Apply warehouse capacity, MOQ, pack-size and budget constraints when data exists.
- FR-AI-006: Explain input values, assumptions, uncertainty and binding constraints.
- FR-AI-007: Provide a safe fallback when AI/forecast services are unavailable.
- FR-AI-008: Never allow an LLM to determine or directly post canonical stock quantities.

### Procurement and communication
- FR-PO-001: Create a purchase order from an approved recommendation or manually.
- FR-PO-002: Support draft, approved, sent, acknowledged, partially received, completed and cancelled states.
- FR-PO-003: Record supplier promised date and actual receipt dates.
- FR-PO-004: Send supplier communication through an approved channel with delivery status tracking.
- FR-PO-005: Incoming webhook events are authenticated, deduplicated and processed asynchronously.

### Sales orders and stock reservations
- FR-ORD-001: Create customer sales orders and check live stock availability (`Available = On-hand - Reserved - Other Holds`).
- FR-ORD-002: Reserve stock transactionally to prevent concurrent overselling; handle partial availability or backorder status explicitly.
- FR-ORD-003: Release reservations on order cancellation and convert reservations into stock issues upon fulfilment/dispatch.
- FR-ORD-004: Incoming supplier stock (`on_order`) must not be treated as physically available stock.

### Risk-based automation and exception handling
- FR-AUTO-001 (Level 1 — Routine automation): Scheduled imports, routine supplier reminders, syncs, and notifications execute automatically within authorised policies; failures are logged and escalated on repeat.
- FR-AUTO-002 (Level 2 — AI-assisted processing): Document extraction, product/supplier matching, message interpretation, and anomaly detection are validated deterministically; ambiguous, low-confidence, incomplete, or inconsistent cases route to a visible human exception queue.
- FR-AUTO-003 (Level 3 — Sensitive decisions): Approving purchase orders, authorising stock corrections, accepting material discrepancies, and financial commitments require explicit authorised human approval.
- FR-AUTO-004 (Exception queue): Support pending review, failed processing, uncertain extraction, data mismatch, repeated failures, retry, reassignment, rejection, escalation, and resolution with preserved source references and actors.

### Audit and reporting
- FR-AUD-001: Record actor, action, entity, timestamp and correlation ID for material business changes.
- FR-REP-001: Show stockout risk, inventory health, supplier delivery performance and recommendation outcomes.
- FR-REP-002: Label estimates and actual measurements distinctly.

## 8. Non-functional requirements

- NFR-SEC-001: Enforce server-side authorization and tenant isolation.
- NFR-DATA-001: Use database transactions and constraints for critical stock/procurement operations.
- NFR-REL-001: Background tasks and webhooks are retryable and idempotent.
- NFR-OBS-001: Provide structured logs, metrics, traces and correlation IDs.
- NFR-PERF-001: Establish measurable response-time and throughput targets after pilot workload discovery.
- NFR-UX-001: Core workflows work on mobile and desktop.
- NFR-A11Y-001: Keyboard access, visible focus, semantic structure and contrast are tested.
- NFR-COST-001: External AI usage is budgeted, capped and optional.
- NFR-DR-001: Backups are automated and restore drills are documented.

## 9. Recommendation policy

Recommendations are decision support, not automatic purchase orders. Every recommendation must include:
- SKU and location;
- inventory position components;
- forecast horizon and method;
- supplier lead-time estimate and sample size;
- safety-stock/service-level assumption;
- proposed reorder quantity;
- capacity and MOQ/pack-size checks;
- data-quality flags;
- confidence / evidence sufficiency;
- model and ruleset version;
- generation timestamp.

## 10. Acceptance criteria

The MVP is accepted only when a pilot user can import imperfect but supported data, review and correct import issues, maintain stock movements, receive a reproducible capacity-aware reorder recommendation, understand its explanation, approve or reject it, create a purchase order, record supplier confirmation and receive goods without duplicate stock posting. Tenant isolation, audit history, failure handling and core automated tests must pass.

## 11. Open questions

See `FOUNDATION_DECISIONS.md`, `MARKET_RESEARCH_PLAN.md`, and `STATUS.md`. No unsupported business or accuracy claim may be used in product copy.
