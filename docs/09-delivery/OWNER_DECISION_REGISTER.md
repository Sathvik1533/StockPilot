# StockPilot — Owner Decision Register

**Owner:** StockPilot Project Owner  
**Governance framework:** [`FOUNDER_DEVELOPMENT_AND_OWNERSHIP_FRAMEWORK.md`](./FOUNDER_DEVELOPMENT_AND_OWNERSHIP_FRAMEWORK.md) (Section 9)  
**Purpose:** Track important product, technical, and workflow decisions made or approved by the project owner, including trade-offs and whether the owner can explain each decision independently.

> [!NOTE]
> An AI agent's suggestion is not automatically an approved project decision. Record architectural changes in [`../03-architecture/ARCHITECTURE_DECISIONS.md`](../03-architecture/ARCHITECTURE_DECISIONS.md) (using [`../templates/ADR_TEMPLATE.md`](../templates/ADR_TEMPLATE.md)) alongside entries here.

---

## Decision Register

| Decision ID | Date | Subject | Options | Chosen approach | Reason | Trade-offs | Owner understanding | Review date |
|---|---|---|---|---|---|---|---|---|
| `DEC-001` | 2026-12-01 | Initial repository layout and Git branch strategy | (A) Single `main` branch; (B) `main` + `develop` + isolated `feature/*`, `fix/*`, `hotfix/*`, `release/*` branches with PR approval | Option B (`main` + `develop` + isolated feature branches) | Keeps `main` stable, separates integration (`develop`), prevents half-built features from mixing, and enforces owner review before merge | Slightly more Git steps (branching, PRs) in exchange for safety, clean history, and learning Git discipline | Pending owner review | End of Milestone 0 |

---

## Entry Template (Copy for New Decisions)

| Field | Description |
|---|---|
| **Decision ID** | `DEC-XXX` |
| **Date** | `YYYY-MM-DD` |
| **Subject** | What was decided |
| **Options** | Alternatives considered |
| **Chosen approach** | Final decision |
| **Reason** | Why it was selected |
| **Trade-offs** | What is gained and sacrificed |
| **Owner understanding** | Yes (can explain independently) / Partial / Needs review |
| **Review date** | When the decision should be reconsidered |
