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
| `DEC-001` | 2026-12-01 | Initial repository layout and Git branch strategy | (A) Single `main` branch; (B) `main` + `develop` + isolated `feature/*`, `fix/*`, `hotfix/*`, `release/*` branches with PR approval | Option B (`main` + `develop` + isolated feature branches) *(Superseded by `DEC-002`)* | Keeps `main` stable, separates integration (`develop`), prevents half-built features from mixing, and enforces owner review before merge | Slightly more Git steps (branching, PRs) in exchange for safety, clean history, and learning Git discipline | Yes (reviewed) | Superseded by `DEC-002` |
| `DEC-002` | 2026-12-01 | Adopt GitHub Flow for solo/early development | (A) Keep `main` + `develop`; (B) GitHub Flow (`main` + isolated `feature/`, `fix/`, `docs/`, `chore/` PRs) | Option B (GitHub Flow) | Avoids unnecessary `develop` branch overhead while keeping `main` protected by PRs and CI | Introduce `develop` later only if a documented multi-team need arises | Yes | Milestone M3 |
| `DEC-003` | 2026-12-02 | Scope & sequencing: Sales Orders, Public Site, `.NET`, `n8n`, Parallel Discovery | Defer vs. include Sales Orders; build marketing site early vs. late; introduce `n8n`/`.NET` adapter now vs. defer | Include Sales Orders as Slice 2; build Public Site as next demonstrable milestone; `.NET` boundary-only; defer `n8n`; parallel discovery | Keeps early delivery focused and demonstrable while preserving extensibility without premature infrastructure | Slightly broader MVP roadmap; mitigated by strict vertical slicing and keeping marketing site separate from SaaS | Yes | After Slice 1 & 2 |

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
