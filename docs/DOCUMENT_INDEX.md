# Document Index and Cross-Reference Map

| Area | Primary document | Supporting documents |
|---|---|---|
| Product direction | `01-product/PRODUCT_VISION.md` | PRD, foundation decisions, personas |
| Requirements/scope | `01-product/PRD.md` | MVP boundaries, traceability |
| Market validation | `02-market/MARKET_RESEARCH_PLAN.md` | Personas, foundation decisions |
| Runtime architecture | `03-architecture/SYSTEM_DESIGN.md` | ADRs, data model, event catalog |
| Technical decisions | `03-architecture/ARCHITECTURE_DECISIONS.md` | System design |
| Data ownership | `03-architecture/DATA_MODEL.md` | API contracts, security |
| API surface | `04-data-and-api/API_CONTRACTS.md` | Data model, event catalog |
| Async integration | `04-data-and-api/EVENT_CATALOG.md` | System design, integrations |
| AI policy | `05-ai-ml/AI_ML_STRATEGY.md` | Forecasting, reorder, evaluation |
| Forecast logic | `05-ai-ml/FORECASTING_SPEC.md` | AI strategy, model evaluation |
| Reorder logic | `05-ai-ml/REORDER_ENGINE_SPEC.md` | Data model, PRD |
| Frontend system | `06-design-system/FRONTEND_DESIGN_STRATEGY.md` | Page spec, tokens, QA |
| 3D warehouse | `06-design-system/3D_WAREHOUSE_SPECIFICATION.md` | Data model, reorder spec |
| Quality | `07-engineering/TESTING_STRATEGY.md` | Traceability, PRD |
| Deployment | `07-engineering/CI_CD.md` | System design, runbook |
| Operations | `08-operations/RUNBOOK.md` | Observability, security |
| Delivery | `09-delivery/IMPLEMENTATION_ROADMAP.md` | MVP boundaries, STATUS |
| Requirement lineage | `09-delivery/TRACEABILITY_MATRIX.md` | All requirements and tests |

## Change propagation

A change to a product requirement must be assessed against architecture, data model, APIs, AI rules, frontend, tests, roadmap and traceability. Record the impact in the PR and update every affected document.

## Root governance files

- `../AGENTS.md`: mandatory coding-agent rules.
- `../README.md`: project entry point and source-of-truth precedence.
- `../STATUS.md`: current project state and blockers.
- `../MILESTONES.md`: outcome-based delivery milestones.
- `../VERSIONS.md`: documentation/software version policy.
- `../EXIT_CRITERIA.md`: objective completion gates.
- `../CHANGELOG.md`: document and product change history.
