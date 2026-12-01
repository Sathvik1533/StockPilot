# Domain Event Catalog

**Status:** Initial event vocabulary. Events are internal contracts and may evolve through versioning.

| Event | Producer | Consumers / effects |
|---|---|---|
| `inventory.stock_received` | Receipt workflow | Balance projection, supplier lead-time observation, audit |
| `inventory.stock_adjusted` | Inventory | Balance projection, audit, discrepancy report |
| `inventory.stock_issued` | Inventory | Balance projection, demand history where appropriate |
| `procurement.po_created` | Procurement | Audit, outbox notification |
| `procurement.po_approved` | Procurement | Supplier communication intent |
| `procurement.po_sent` | Integration | Message tracking |
| `supplier.confirmation_received` | Webhook/manual entry | PO expected date/status |
| `supplier.delivery_delayed` | Supplier workflow | Risk alert, reminder |
| `documents.uploaded` | Document intake | OCR job |
| `documents.extraction_completed` | OCR worker | Review queue |
| `imports.completed` | Import worker | Dashboard refresh, audit |
| `forecast.completed` | Forecast worker | Recommendation generation |
| `recommendation.created` | Reorder engine | User notification |
| `recommendation.approved` | User workflow | Draft PO creation |
| `integration.delivery_failed` | Integration worker | Retry/alert |

## Event envelope

Include `event_id`, `event_type`, `schema_version`, `occurred_at`, `organization_id`, `aggregate_type`, `aggregate_id`, `correlation_id`, and minimal payload.

## Delivery semantics

Assume at-least-once delivery. Consumers must be idempotent. Do not assume global event ordering. For order-sensitive aggregates, enforce sequence/version checks.
