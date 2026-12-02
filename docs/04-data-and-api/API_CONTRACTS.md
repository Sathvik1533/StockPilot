# API Contracts — Initial Outline

**Status:** Draft; OpenAPI schemas to be generated from implementation and reviewed.  
**Base path:** `/api/v1`

## Conventions

- JSON request/response unless file upload.
- Consistent pagination and error envelope.
- Tenant scope derived from authenticated membership, not trusted from arbitrary client-supplied organization ID.
- Use UTC timestamps in API payloads; render in organization timezone.
- Use idempotency keys for create/execute operations where retries may occur.
- Version breaking contracts explicitly.

## Initial endpoint groups

### Identity and organizations
- `GET /me`
- `GET /organizations`
- `POST /organizations`
- `GET /organizations/{organization_id}/members`

### Master data
- `GET/POST /products`
- `GET/PATCH /products/{product_id}`
- `GET/POST /suppliers`
- `GET/POST /warehouses`
- `GET/POST /storage-locations`

### Inventory
- `GET /inventory/balances`
- `GET /inventory/movements`
- `POST /inventory/receipts`
- `POST /inventory/adjustments`
- `POST /inventory/reconciliations`

### Imports and documents
- `POST /imports`
- `GET /imports/{batch_id}`
- `GET /imports/{batch_id}/errors`
- `POST /imports/{batch_id}/commit`
- `POST /documents`
- `GET /documents/{document_id}/extraction`
- `POST /documents/{document_id}/review`

### Intelligence
- `POST /forecast-runs`
- `GET /forecast-runs/{run_id}`
- `POST /reorder-runs`
- `GET /recommendations`
- `GET /recommendations/{recommendation_id}`
- `POST /recommendations/{id}/approve`
- `POST /recommendations/{id}/reject`
- `POST /simulations`

### Procurement
- `GET/POST /purchase-orders`
- `GET/PATCH /purchase-orders/{po_id}`
- `POST /purchase-orders/{po_id}/approve`
- `POST /purchase-orders/{po_id}/send`
- `POST /purchase-orders/{po_id}/receipts`

### Sales orders and reservations
- `GET/POST /sales-orders`
- `GET/PATCH /sales-orders/{order_id}`
- `POST /sales-orders/{order_id}/reserve`
- `POST /sales-orders/{order_id}/fulfil`
- `POST /sales-orders/{order_id}/cancel`

### Workflow exceptions
- `GET /exceptions`
- `POST /exceptions/{exception_id}/retry`
- `POST /exceptions/{exception_id}/resolve`

### Integrations
- `POST /webhooks/whatsapp` (provider verification and inbound events)
- `GET/POST /integrations`
- `GET /integration-events`

## Error envelope

Use a stable structure with machine-readable `code`, human-readable `message`, optional `field_errors`, `request_id` and retryability indicator. Do not expose stack traces or internal secrets.

## Internal intelligence API

FastAPI endpoints should be private/internal where possible:
- `POST /internal/v1/forecast`
- `POST /internal/v1/lead-time-estimate`
- `POST /internal/v1/reorder/calculate`
- `POST /internal/v1/capacity/check`
- `POST /internal/v1/simulations`

Contracts include schema version, tenant-scoped input references or sanitized snapshot, algorithm version and structured outputs. FastAPI returns calculations; Django persists and governs business actions.

## Webhook rules

- Verify signature before accepting event.
- Persist event receipt and provider event ID.
- Return promptly; process asynchronously.
- Deduplicate by provider/event identity.
- Handle retries and out-of-order status events.
- Store minimal payload required for audit/debugging under retention policy.
