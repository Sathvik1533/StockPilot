# Testing Strategy

## Test layers

- Unit: domain calculations, validators, policy functions.
- Integration: Django ORM, PostgreSQL transactions, tenant scope, outbox, Celery tasks.
- Contract: DRF/FastAPI schemas and provider adapters.
- End-to-end: onboarding, import, stock receipt, reorder approval, PO and supplier confirmation.
- Performance: large imports, inventory list, forecast jobs and concurrent receipts.
- Security: tenant IDOR, role escalation, webhook replay, upload validation, rate limits.

## Required edge cases

- Duplicate receipt and webhook.
- Concurrent stock receipts and adjustments.
- Partial receipt and rejected goods.
- Cross-tenant object access.
- Missing sales history.
- Sparse/intermittent demand.
- Supplier lead-time sample too small.
- Missing product dimensions.
- UOM mismatch.
- Warehouse capacity unknown/overflow.
- Forecast service unavailable.
- Redis/provider outage.
- OCR low confidence.
- Invalid and oversized files.
- User retries approval/PO creation.
- Concurrent sales order reservations preventing oversell.
- Order cancellation releasing reservations and backorder handling.
- Workflow exception queue retry, reassignment, and recovery.
- Regression suite confirming new features preserve existing invariants.

## Test data

Use synthetic fixtures and anonymized, permissioned pilot data. Never commit real customer data or secrets. Include a reproducible seed dataset with intentionally messy rows and expected validation results.

## Quality gates

CI must run lint, type checks, migrations check, unit/integration tests and frontend build. E2E and performance suites run on appropriate branches/releases.
