# StockPilot — Source of Truth

**Status:** Baseline draft; product foundation decisions pending  
**Document version:** 0.2.0  
**Last updated:** 2026-12-01

StockPilot is a proposed inventory and procurement decision-support SaaS for Indian MSMEs. Its initial problem is helping a business decide **what to reorder, how much, and when**, while accounting for uncertain demand, supplier lead times, and physical storage constraints.

This repository is the authoritative working specification for human contributors and coding agents. A document is not approved merely because it exists: use its status and decision labels.

## Start here

1. `docs/01-product/PRODUCT_VISION.md`
2. `docs/01-product/PRD.md`
3. `docs/01-product/MVP_BOUNDARIES.md`
4. `docs/02-market/MARKET_RESEARCH_PLAN.md`
5. `docs/03-architecture/SYSTEM_DESIGN.md`
6. `docs/03-architecture/ARCHITECTURE_DECISIONS.md`
7. `docs/04-data-and-api/DATA_MODEL.md`
8. `docs/05-ai-ml/AI_ML_STRATEGY.md`
9. `docs/06-design-system/FRONTEND_DESIGN_STRATEGY.md`
10. `AGENTS.md` and `STATUS.md`

## Source-of-truth rules

- `PRD.md` defines product behaviour and scope.
- `SYSTEM_DESIGN.md` defines runtime boundaries and interactions.
- `DATA_MODEL.md` defines canonical data ownership and invariants.
- `API_CONTRACTS.md` defines externally visible API contracts.
- `AI_ML_STRATEGY.md`, `FORECASTING_SPEC.md`, and `REORDER_ENGINE_SPEC.md` define decision logic.
- `FRONTEND_DESIGN_STRATEGY.md` and `FRONTEND_PAGE_SPEC.md` define user experience.
- `ARCHITECTURE_DECISIONS.md` records accepted technical decisions and alternatives.
- `TRACEABILITY_MATRIX.md` links requirements to design, code areas and tests.
- `STATUS.md` records current progress and unresolved questions.

If two documents conflict, do not guess. Raise a decision issue, update the relevant ADR/spec, then update cross-references. Keep IDs stable.

## Confirmed product foundation

The following product foundation choices are **confirmed**:
- Initial vertical: textile and fabric wholesalers.
- Primary customer: wholesalers and distributors; manufacturers and retailers are future expansion categories.
- Backend: Django + DRF for core workflows; FastAPI for intelligence.
- Architecture: modular monolith with selectively extracted services.
- WhatsApp: supplier purchase-order confirmations and delivery updates.
- Build approach: build our own product using selected open-source components.

See `docs/01-product/FOUNDATION_DECISIONS.md`. These choices are confirmed; detailed customer and workflow assumptions still require validation.

## Project governance files

The repository includes `AGENTS.md`, `README.md`, `STATUS.md`, `MILESTONES.md`, `VERSIONS.md`, `EXIT_CRITERIA.md` and `CHANGELOG.md`.

## Included design reference

`references/Premium_Frontend_Upgrade_Toolkit.docx` is the user's supplied seven-page frontend guide. It is retained as a project reference. The design strategy document maps its recommendations into StockPilot-specific implementation rules.

## Versioning

Use semantic document versions. Every meaningful scope or architecture change must update:
- the affected document;
- `CHANGELOG.md`;
- `STATUS.md`;
- relevant ADRs;
- `TRACEABILITY_MATRIX.md` when requirements or tests change.
