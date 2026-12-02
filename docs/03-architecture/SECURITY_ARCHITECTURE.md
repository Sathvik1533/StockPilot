# Security Architecture

**Status:** Baseline controls; requires threat modelling before pilot.

## Trust boundaries

- Browser ↔ public API.
- Tenant A ↔ Tenant B.
- Application ↔ PostgreSQL/Redis/object storage.
- Application ↔ WhatsApp/email/weather/OCR/LLM providers.
- Webhook provider ↔ inbound webhook endpoint.
- Human user ↔ uploaded files and extracted content.
- Coding/CI environment ↔ production secrets.

## Controls

- Enforce organization membership and role authorization on every server-side request.
- Use secure session or token handling; choose one approach and document CSRF/XSS implications.
- Use TLS, secure cookies, CSRF protection where cookie-based auth applies, CSP and secure headers.
- Store secrets only server-side and use a secrets manager in production.
- Never expose private API keys in browser code or `NEXT_PUBLIC_*` variables.
- Validate request schemas, file sizes, MIME types and file contents; scan uploads where feasible.
- Store documents in private object storage using short-lived signed URLs.
- Verify provider webhook signatures and timestamps; deduplicate and reject replay.
- Apply per-user, per-tenant and endpoint rate limits.
- Use least-privilege DB/service credentials.
- Record security-relevant audit events without logging passwords, tokens, raw invoices or unnecessary personal data.
- Encrypt backups and test restoration.
- Set AI provider spending limits, request quotas, retention controls and data-sharing review.
- Treat OCR and LLM outputs as untrusted suggestions; require validation and human review before business posting.

## Threat scenarios to test

- Cross-tenant IDOR.
- Role escalation.
- Duplicate/replayed webhook.
- Malicious or oversized upload.
- Formula injection in exported CSV.
- Prompt injection in invoice/document content.
- Secret leakage in frontend bundle/logs.
- Brute force and credential stuffing.
- SSRF via document URL/import URL if such feature is added.
- Race condition causing duplicate receipt or oversell.
- Unauthorized supplier contact or message.

## Privacy

Collect only data needed for the workflow. Define retention, access, deletion, consent/notice and incident processes. Assess applicable Indian privacy law and current rules with qualified counsel before commercial launch. Do not treat this document as legal advice.

## Multi-tenant isolation matrix

Every layer must enforce `organization_id` isolation explicitly:
- **Database queries:** All tenant-owned tables carry `organization_id` (directly or via constrained parent) and queries filter by the authenticated tenant context.
- **API endpoints:** Derive `organization_id` from authenticated `Membership` on the server; never trust client-supplied tenant IDs.
- **Permissions:** Role checks (`Owner/Admin`, `Procurement Manager`, `Warehouse Operator`, `Read-only Analyst`) are evaluated per `organization_id` membership on the backend.
- **Background jobs:** Celery/async tasks carry `organization_id` in task payloads and re-verify tenant ownership before reading or mutating records.
- **File imports:** CSV/XLSX `ImportBatch` and `ImportRow` staging records are strictly scoped to `organization_id` with no cross-tenant lookup during SKU/supplier matching.
- **Integrations:** Inbound webhooks and adapters resolve `organization_id` from verified integration credentials/signatures before touching domain services.
- **Audit events:** `AuditEvent` records `organization_id`, `actor_id`, `correlation_id`, and `workflow_execution_id` and is queryable only within that tenant.
- **Automated tests:** Include cross-tenant IDOR tests across API endpoints, imports, background jobs, and adapters.
