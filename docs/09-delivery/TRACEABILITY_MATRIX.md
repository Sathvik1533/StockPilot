# Requirements Traceability Matrix

| Requirement ID | Requirement | Design source | API/domain area | Test evidence |
|---|---|---|---|---|
| FR-TEN-002 | Tenant-scoped access | `SECURITY_ARCHITECTURE.md`, `DATA_MODEL.md` | All tenant APIs | Cross-tenant integration tests |
| FR-INV-001 | Stock movement ledger | `DATA_MODEL.md`, ADR-007 | Inventory | Movement and balance tests |
| FR-INV-004 | Duplicate receipt prevention | `SYSTEM_DESIGN.md`, `EVENT_CATALOG.md` | Receipts/webhooks | Idempotency tests |
| FR-DATA-001 | CSV/XLSX import | `DATA_IMPORT_GUIDE.md` | Imports | Dirty fixture tests |
| FR-AI-001 | Forecast data sufficiency | `FORECASTING_SPEC.md` | Forecast runs | Sparse-history tests |
| FR-AI-003 | Supplier lead-time estimate | `REORDER_ENGINE_SPEC.md` | Supplier observations | Small-sample/outlier tests |
| FR-AI-004 | Dynamic reorder | `REORDER_ENGINE_SPEC.md` | Reorder runs | Deterministic calculation tests |
| FR-AI-005 | Capacity constraints | `3D_WAREHOUSE_SPECIFICATION.md`, `REORDER_ENGINE_SPEC.md` | Capacity check | Unknown/overflow tests |
| FR-AI-006 | Explainable recommendation | `AI_ML_STRATEGY.md` | Recommendations | Reproducibility tests |
| FR-PO-001 | PO from approved recommendation | `PRD.md`, ADR-008 | Procurement | Approval workflow tests |
| FR-PO-005 | Secure idempotent webhook | `INTEGRATIONS.md`, `SECURITY_ARCHITECTURE.md` | Webhooks | Signature/replay tests |
| NFR-UX-001 | Responsive workflows | `FRONTEND_DESIGN_STRATEGY.md` | Frontend | Playwright viewport tests |
| NFR-DR-001 | Backup and restore | `RUNBOOK.md` | Infrastructure | Restore drill evidence |

Add rows for every new requirement. Link actual test paths and PRs once implementation begins.
