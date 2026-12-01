# StockPilot Exit Criteria

**Purpose:** Define objective completion gates. A milestone is not complete because the UI looks finished or an agent reports success.

## Product discovery exit
- [ ] Initial customer segment and buyer confirmed through interviews.
- [ ] Current-state workflow documented.
- [ ] Realistic, permissioned sample data inspected.
- [ ] Problem frequency and business impact evidenced.
- [ ] Pilot candidate and success measures identified.
- [ ] PRD and MVP exclusions approved.

## Architecture exit
- [ ] System context and component boundaries reviewed.
- [ ] Django owns canonical business transactions.
- [ ] FastAPI boundary and contracts documented.
- [ ] PostgreSQL data ownership and tenant model reviewed.
- [ ] Critical invariants, idempotency and outbox strategy documented.
- [ ] ADRs accepted or explicitly deferred.
- [ ] Security/threat model reviewed.

## Core inventory/procurement exit
- [ ] Stock movements are auditable and corrections use explicit movements.
- [ ] Balance projection reconciles to movement ledger.
- [ ] Concurrent updates cannot silently lose stock movements.
- [ ] Duplicate receipt and webhook processing is prevented.
- [ ] Partial receipts and rejected quantities work.
- [ ] Cross-tenant and role-based access tests pass.
- [ ] Import errors are visible and recoverable.

## Intelligence exit
- [ ] Forecast compared with simple baseline using time-based backtesting.
- [ ] Data sufficiency rules are enforced.
- [ ] Supplier lead-time estimate includes sample size and uncertainty.
- [ ] Reorder calculation is deterministic and versioned.
- [ ] Capacity result is unknown when required data is missing.
- [ ] Recommendation explanation includes inputs, assumptions and constraints.
- [ ] No AI/LLM can autonomously post stock or approve/send a PO.
- [ ] Fallback exists when intelligence service is unavailable.

## Integration exit
- [ ] WhatsApp provider setup and current policy requirements verified.
- [ ] Consent/contact and template process documented.
- [ ] Webhook signature and replay protection tested.
- [ ] Retries and failed-event handling tested.
- [ ] Manual fallback exists.
- [ ] n8n cannot bypass application authorization or write directly to core tables.

## Frontend exit
- [ ] Critical journeys work on mobile and desktop.
- [ ] Loading, empty, error, success and disabled states exist.
- [ ] Keyboard navigation and visible focus work.
- [ ] Contrast and semantic accessibility reviewed.
- [ ] 3D is lazy-loaded and has a useful 2D fallback.
- [ ] Reduced-motion preference respected.
- [ ] No secrets or unsupported product claims in frontend.

## Production/pilot exit
- [ ] CI pipeline is green and deployment is repeatable.
- [ ] Secrets are managed outside source control.
- [ ] Error tracking, logs and operational metrics work.
- [ ] Database backup and restore drill completed.
- [ ] Security review completed with no unresolved critical/high findings.
- [ ] Runbooks and incident contacts exist.
- [ ] UAT passed by pilot users.
- [ ] Baseline and post-launch measurement plan agreed.
- [ ] Known limitations and support process communicated.

## Final release rule

Any unchecked critical criterion blocks production release. Exceptions require a documented risk acceptance by the product owner and responsible technical owner.
