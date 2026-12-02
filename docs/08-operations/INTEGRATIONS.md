# Integrations Strategy

## WhatsApp Business Platform

First candidate use case: supplier PO confirmation and delivery-date updates, subject to foundation confirmation and provider readiness.

Requirements:
- Official Cloud API or approved provider.
- Business onboarding and number setup.
- Approved templates for business-initiated messages where required.
- Consent/contact governance and opt-out handling.
- Signature verification, event deduplication and status handling.
- Track queued/sent/delivered/read/failed states where available.
- Retry transient errors; dead-letter permanent failures.
- Never assume a supplier response is structured; provide manual fallback.
- Confirm current Meta policies, pricing and eligibility before launch.

## n8n

Use for scheduled reminders, daily summaries, non-critical notifications and external orchestration. Call StockPilot APIs with scoped credentials. n8n must not write directly to core database tables or implement tenant authorization/business invariants.

## Email

Use for invitations, password flows (if configured), PO copies and operational notices. Track delivery errors and avoid sending sensitive data unnecessarily.

## Weather/calendar

Only add weather, holidays or local event data when a relevant SKU/category hypothesis exists and backtesting shows useful signal. Do not assume a general weather API improves all demand forecasts.

## Tally/ERP/Sheets

Start with CSV/XLSX import/export and documented templates. Native integrations require customer demand, stable APIs and permission review.

## Standard Integration Adapter Contract

All external channels (spreadsheets, email, WhatsApp, document capture/OCR, ERP APIs, accounting systems, custom adapters) must sit behind a common adapter boundary so core business services consume normalized, validated representations rather than channel-specific formats:

1. Source identification
2. Authentication and permissions
3. Data capture
4. Source reference preservation
5. Mapping to canonical StockPilot representation
6. Deterministic validation and reconciliation
7. Delivery to authorized StockPilot business service
8. Synchronisation status tracking
9. Explicit error handling and exception-queue routing
10. Retry policy and idempotency protection
11. Audit history

## .NET and SQL Server Customer Environments

- StockPilot retains its Python (Django + DRF, selective FastAPI) and PostgreSQL core; do not rewrite StockPilot's stack to match customer ERP internals.
- Never modify customer ERP or SQL Server databases directly.
- Integrate incrementally via documented customer APIs, scheduled/validated exports, or a bounded read/sync adapter proposed via an explicit ADR if a pilot customer genuinely requires it.
