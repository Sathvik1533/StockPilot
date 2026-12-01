# Reusable Code Patterns

**Purpose:** Separate **universal, reusable engineering patterns** (which belong in every serious application) from **StockPilot-specific business logic** (which belongs only to textile/MSME inventory & procurement).

---

## Reusable Patterns vs. StockPilot-Specific Logic

| Concern | Reusable Pattern (Transferable Anywhere) | StockPilot-Specific Business Logic |
|---|---|---|
| **Quantity & money history** | **Immutable Append-Only Ledger + Derived Projection** (never silently overwrite historical rows; post compensating/reversing entries) | Textile/fabric roll movements (`RECEIPT`, `ISSUE`, `ADJUSTMENT`, `RETURN`) and physical capacity units |
| **Multi-customer safety** | **Server-Side Tenant Scoping** (derive tenant from authenticated membership/context, enforce on every query & write) | Organization roles (owner, warehouse manager, buyer) for MSME wholesalers |
| **Reliable side effects** | **Transactional Outbox** (save business row + outbox record in one DB transaction; worker publishes asynchronously) | Dispatching WhatsApp supplier PO confirmations & delivery update jobs |
| **Safe retries** | **Idempotency Keys** (deduplicate retried POSTs and external webhooks using unique constraint + stored outcome) | Preventing duplicate PO goods receipts or duplicate supplier webhook updates |
| **AI + Deterministic math** | **Deterministic Core + Optional AI Explanation Wrapper** (pure, versioned, reproducible math functions; AI never mutates canonical state) | Reorder point, safety stock, supplier lead-time stats, and human-approved PO recommendations |
| **Frontend reliability** | **Explicit State Machine UI** (`loading`, `empty`, `error`, `success`, `disabled`, accessible focus & keyboard nav) | 3D warehouse bay visualisation with 2D fallback and reorder recommendation review cards |

---

## Pattern Notes Template (Fill In With Concrete Examples As You Build)

```markdown
### Pattern: <Pattern Name>
- **Problem it solves across projects:** 
- **Minimal framework-agnostic shape:** (pseudocode or small reference in `learning/practice/`)
- **Common mistakes / anti-patterns:** 
- **How StockPilot uses it:** 
- **How another project (e.g., fintech / SaaS / booking) uses it:** 
```
