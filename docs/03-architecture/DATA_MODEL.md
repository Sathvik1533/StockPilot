# Canonical Data Model

**Status:** Conceptual model; detailed ERD and migrations follow after discovery.  
**Related:** `SYSTEM_DESIGN.md`, `API_CONTRACTS.md`, `SECURITY_ARCHITECTURE.md`

## Core entities

### Tenant and identity
- Organization(id, name, status, timezone, base_currency)
- User(id, identity fields)
- Membership(id, organization_id, user_id, role, status)
- Role/Permission (Django auth or explicit role mapping)

### Catalogue and supply
- Product(id, organization_id, sku, name, description, base_uom, dimensions, status)
- UnitOfMeasure(id, code, dimension_type)
- UnitConversion(id, organization_id, from_uom, to_uom, factor, effective dates)
- Supplier(id, organization_id, name, contact metadata, status)
- SupplierProduct(id, supplier_id, product_id, supplier_sku, MOQ, pack_size, quoted lead time, price history reference)

### Warehouse and inventory
- Warehouse(id, organization_id, name, address metadata)
- StorageLocation(id, warehouse_id, code, capacity type, capacity value, unit)
- InventoryBalance(id, organization_id, product_id, location_id, on_hand, reserved, version)
- StockMovement(id, organization_id, product_id, location_id, movement_type, quantity, UOM, source reference, occurred_at, actor)
- StockReservation(id, product_id, location_id, quantity, status, reference)

### Sales and fulfilment (conceptual)
- Customer(id, organization_id, name, contact metadata, status)
- SalesOrder(id, organization_id, customer_id, status, created_at, promised_dispatch_date)
- SalesOrderItem(id, sales_order_id, product_id, requested_qty, reserved_qty, fulfilled_qty, UOM)
- StockReservation(id, organization_id, sales_order_item_id, product_id, location_id, quantity, status, reference)

### Procurement
- PurchaseOrder(id, organization_id, supplier_id, status, currency, created_at, expected_date, approved_by)
- PurchaseOrderLine(id, purchase_order_id, product_id, ordered_qty, received_qty, unit_price, UOM)
- GoodsReceipt(id, purchase_order_id, received_at, status, external_reference)
- GoodsReceiptLine(id, goods_receipt_id, PO line, accepted_qty, rejected_qty, reason)
- SupplierDeliveryObservation(id, supplier_product_id, ordered_at, promised_at, received_at, observed_lead_days, quality flags)

### Workflow automation and exceptions
- WorkflowExecution(id, organization_id, workflow_type, trigger_source, status, correlation_id, idempotency_key, attempts, started_at, finished_at)
- ExceptionItem(id, organization_id, workflow_execution_id, category, status, reason, source_ref, assigned_role, resolved_by, resolved_at)

### Data ingestion
- ImportBatch(id, organization_id, source_type, filename, checksum, status, created_by)
- ImportRow(id, batch_id, row_number, raw_payload, normalized_payload, validation_status, errors)
- Document(id, organization_id, object_key, document_type, checksum, status)
- ExtractionResult(id, document_id, extractor_version, fields_json, confidence_json, review_status)

### Intelligence and audit
- ForecastRun(id, organization_id, product_id, location_id, horizon, model_version, input_snapshot_ref, status, metrics)
- ForecastPoint(id, forecast_run_id, target_date, predicted_qty, lower_bound, upper_bound)
- ReorderRecommendation(id, organization_id, product_id, location_id, generated_at, ruleset_version, inputs_json, outputs_json, confidence, status)
- AuditEvent(id, organization_id, actor_id, action, entity_type, entity_id, occurred_at, correlation_id, metadata)
- OutboxEvent(id, aggregate_type, aggregate_id, event_type, payload, created_at, published_at, attempts)
- IdempotencyRecord(id, organization_id, key, request_hash, response_ref, status)

## Critical invariants

1. Every tenant-owned row is scoped to `organization_id` directly or through a constrained parent.
2. SKU uniqueness is organization-scoped unless product policy says otherwise.
3. Stock movement quantities have explicit units and sign/type semantics.
4. Stock ledger entries are not silently edited after posting; corrections use reversal/adjustment records.
5. PO received quantity cannot exceed ordered quantity without an explicit over-receipt policy.
6. Receipt posting and stock movement creation occur in one transaction.
7. Duplicate source event/document/receipt is detected through stable keys/checksums and review rules.
8. Inventory balance is reconciled against movement ledger.
9. UOM conversion must be dimensionally valid; do not convert weight to length without explicit business conversion.
10. Recommendations retain the input snapshot and algorithm/ruleset version used to generate them.

## Inventory position and availability

Do not equate on-hand with available stock or treat incoming supplier stock as physically available:
- **`on_hand`:** Physical units currently held in warehouse locations, derived/reconciled from posted `StockMovement` records.
- **`reserved`:** Units committed to open/approved `SalesOrder` items via active `StockReservation` records (not yet dispatched).
- **`other_holds`:** Units temporarily blocked for damage, inspection, or quarantine (`0` when unused).
- **`available_qty`:** `on_hand - reserved - other_holds` (incoming supplier stock is never included).
- **`on_order`:** Quantities on approved/sent supplier `PurchaseOrder` lines not yet received.
- **`in_transit`:** Shipped supplier or inter-warehouse stock not yet received into warehouse `on_hand` (tracked when shipment notices exist).
- **`dispatched`:** Units issued out for fulfilled `SalesOrder`s via outbound `StockMovement`s (reducing `on_hand` and releasing the matching `reserved` quantity).
- **`inventory_position`:** `available_qty + confirmed_incoming - backordered_or_allocated` (where `confirmed_incoming` comes from `on_order` / `in_transit` per documented policy without double counting).

## Concurrency, idempotency, and schema standard

- **Idempotency** prevents the same logical operation (retried button click, duplicate webhook) from applying twice (`IdempotencyRecord`).
- **Concurrency control** prevents simultaneous requests from overselling or corrupting balances (`SELECT ... FOR UPDATE` row locking or optimistic `version` checks inside `@transaction.atomic`). Never approve or reserve a sales order from a stale stock read.
- **15-point entity standard (before writing migrations):** Document business purpose, owning module, primary identity, relationships, required fields, uniqueness/integrity constraints, validation, derived values, state transitions, transaction boundaries, concurrency risks, idempotency, audit requirements, failure/retry behaviour, and test cases.

## Capacity model

Capacity may be measured by volume, weight, pallet positions, bins, floor area or business-defined units. A volume-only model is insufficient when stacking, shape, segregation or handling rules matter. Unknown dimensions mean capacity fit is unknown, not automatically safe.
