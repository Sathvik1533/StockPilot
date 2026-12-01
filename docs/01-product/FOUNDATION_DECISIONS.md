# Product Foundation Decisions

**Status:** Confirmed by product owner for initial product direction  
**Version:** 0.2.0  
**Purpose:** This document is authoritative for the initial StockPilot product foundation.

| Decision | Confirmed direction | Boundary |
|---|---|---|
| Initial industry | Textile and fabric wholesalers | Initial vertical; validate specific subsegment and workflows in discovery |
| Primary customer | Wholesalers and distributors | Main MVP audience |
| Future customer categories | Manufacturers and retailers | Possible expansion; not equal-priority MVP audiences |
| Backend | Django + Django REST Framework for core business; FastAPI for intelligence | Django owns canonical business transactions; FastAPI computes through explicit contracts |
| Architecture | Modular monolith with selectively extracted services | Do not start with distributed microservices |
| WhatsApp first use case | Supplier purchase-order confirmations and delivery updates | Requires provider onboarding, policy/consent checks, verified webhooks and manual fallback |
| Implementation philosophy | Build StockPilot as our own product using selected open-source components | Own domain logic and product experience; reuse proven libraries/frameworks, do not blindly fork an ERP |

## Product focus

StockPilot initially serves textile/fabric wholesalers and distributors. Manufacturers and retailers are considered future customer categories, not part of the initial MVP's equal-priority scope.

The product improves the existing purchasing and inventory workflow rather than forcing businesses to replace every current tool. Spreadsheet import and manual correction remain first-class onboarding paths.

## Technical ownership boundaries

- Django + DRF: identity integration, tenant permissions, master data, inventory ledger, procurement, audit, imports and canonical writes.
- FastAPI: stateless/versioned forecasting, lead-time estimation, reorder computation and capacity/simulation endpoints where separation is justified.
- PostgreSQL: canonical transactional data and initially search.
- Redis/Celery: asynchronous execution and caching; not the system of record.
- n8n: optional non-critical orchestration; never owns business rules or direct database writes.

## Still to validate (not foundation blockers)

- Exact initial geography and commercial cluster within Mumbai.
- Textile subsegment and SKU/unit patterns.
- Typical business size, number of SKUs, warehouses and suppliers.
- Data availability and quality.
- Buyer willingness to pay and pilot success measures.
- Exact capacity model (volume, weight, rolls, racks, bins, floor area or mixed).
- WhatsApp provider onboarding, templates, consent and current charges.

## Decision governance

Changes to these confirmed choices require an explicit product-owner decision and updates to PRD, architecture, roadmap, traceability and CHANGELOG. Technical implementation details remain subject to ADR review.
