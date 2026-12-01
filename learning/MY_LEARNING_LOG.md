# Reusable Personal Engineering Learning Log

**Purpose:** A portable, cross-project learning log capturing skills, mental models, coding practice, debugging wins, and transferable engineering lessons gained while building StockPilot and future projects.

> **Relationship to StockPilot governance:** StockPilot-specific milestone tracking lives in [`../docs/09-delivery/MY_LEARNING_LOG.md`](../docs/09-delivery/MY_LEARNING_LOG.md) and [`../docs/09-delivery/FOUNDER_DEVELOPMENT_AND_OWNERSHIP_FRAMEWORK.md`](../docs/09-delivery/FOUNDER_DEVELOPMENT_AND_OWNERSHIP_FRAMEWORK.md). This `learning/` workspace supplements those governance files and is designed to be carried forward into any future software project.

---

## Mandatory 9-Step Learning Loop (Per Major Milestone)

Before marking any major milestone complete, complete every step below:

- [ ] **1. Predict:** Write down your prediction of what files, data flow, and logic are needed *before* asking an agent to code.
- [ ] **2. Manual example:** Write at least one small example manually in `learning/practice/`.
- [ ] **3. Read & understand:** Inspect the agent-generated implementation line by line.
- [ ] **4. Trace execution:** Trace a full request or job from entry point to database and back.
- [ ] **5. Test:** Write or modify at least one automated test yourself.
- [ ] **6. Controlled debug:** Practise diagnosing an isolated practice bug (never in stable app code) and record it in [`DEBUGGING_DIARY.md`](./DEBUGGING_DIARY.md).
- [ ] **7. Explain solo:** Explain the concept in plain language without AI assistance.
- [ ] **8. Reimplement:** Build a simplified version independently in `learning/practice/`.
- [ ] **9. Transfer:** Complete a non-StockPilot exercise in [`PROJECT_TRANSFER_EXERCISES.md`](./PROJECT_TRANSFER_EXERCISES.md).

---

## Periodic Progress Scorecard

Rate each area periodically from `0` (no understanding) to `5` (can independently implement, debug, and teach/transfer):

| Skill Area | Baseline (M0) | Current Score (0–5) | Evidence / Notes | Next Target |
|---|---:|---:|---|---|
| Conceptual understanding | — | — | | |
| Independent coding | — | — | | |
| Code reading | — | — | | |
| Debugging | — | — | | |
| Testing | — | — | | |
| Architectural reasoning | — | — | | |
| Transfer to other projects | — | — | | |

---

## Reusable Log Template

```markdown
### [YYYY-MM-DD] — <Topic / Milestone>

- **Project context:** (e.g., StockPilot M1 / Transfer exercise)
- **My prediction before coding:** 
- **Manual code I wrote:** (link to file in `learning/practice/`)
- **Execution flow traced:** 
- **Test I wrote or modified:** 
- **Controlled debugging exercise:** (link to `DEBUGGING_DIARY.md` entry)
- **Plain-English explanation (written solo):** 
- **Simplified independent reimplementation:** 
- **Transferable takeaway for future projects:** 
- **Self-assessment scores updated?** Yes / No
```

---

## Entries

### [2026-12-01] — Milestone 0: Repository Structure, Git Branches & Learning System Setup

- **Project context:** StockPilot initial repository setup
- **My prediction before coding:** _(Write what you expected `.gitignore`, `main`, `develop`, and `feature/*` branches to do)_
- **Manual code I wrote:** _(Complete the Git exercise in `learning/practice/Git/` and record file path here)_
- **Execution flow traced:** Local edit → `git status` → `git diff` → `git add` → `git commit` → PR to `develop` → release merge to `main`.
- **Test I wrote or modified:** N/A (documentation & Git setup)
- **Controlled debugging exercise:** _(Try creating a harmless branch conflict in `learning/practice/Git/` and resolving it)_
- **Plain-English explanation (written solo):** _(Write in your own words why `main`, `develop`, and `feature/*` are separated)_
- **Simplified independent reimplementation:** _(Initialise a tiny throwaway practice repo inside `learning/practice/Git/` yourself)_
- **Transferable takeaway for future projects:** Any multi-developer or AI-assisted codebase needs a clean separation between stable (`main`), integration (`develop`), and isolated feature work (`feature/*`).
- **Self-assessment scores updated?** Pending owner baseline rating
