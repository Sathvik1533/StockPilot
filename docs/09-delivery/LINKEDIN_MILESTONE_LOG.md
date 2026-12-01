# StockPilot — LinkedIn Milestone Trigger Protocol & Publishing Log

**Owner:** StockPilot Project Owner  
**Purpose:** Turn verified StockPilot engineering and product milestones into honest, evidence-backed LinkedIn posts without exaggerating progress or publishing without owner approval.

---

## LinkedIn Milestone Trigger Protocol

Whenever a StockPilot milestone is completed:

1. **Identify and verify:** Confirm the milestone against actual project evidence (merged PRs, commits, tests run, docs updated, and [`../../EXIT_CRITERIA.md`](../../EXIT_CRITERIA.md)).
2. **Assess significance:** Check whether it represents a meaningful professional learning or engineering achievement (never recommend a post for trivial commits).
3. **Notify owner:** Alert the project owner that this milestone is a potential LinkedIn publishing opportunity.
4. **Explain why:** State clearly why the milestone is worth sharing.
5. **Separate contributions honestly:**
   - Work personally completed by the project owner.
   - Work assisted or completed by AI agents.
   - Decisions and understanding owned by the project owner.
6. **Suggest a story angle:** Propose a relatable, honest narrative angle with a strong opening hook.
7. **Draft the post:** Write a draft in the owner's natural, honest voice highlighting technical learning, problem-solving, ownership, and real evidence.
8. **Ground every claim:** Never invent achievements, metrics, user numbers, experience, or unverified progress.
9. **Never publish automatically:** The project owner must review and approve every post before publishing.

---

## Milestone Publishing Tracker

| Milestone | Completion Date | Evidence (Commits / PRs / Checks) | Personal Contribution | AI-Agent Contribution | Lessons Learned | LinkedIn Post Status |
|---|---|---|---|---|---|---|
| M0 — Repository & Engineering Foundation | Pending owner sign-off & PR merges | Initial baseline (`7eddbc0`), workflow/CI (`cc7d3d6`), ownership docs (`8ec27d2`), learning system (`e33b072`), standard README (pending commit) | Owner product/governance direction, approvals, and pending M0 Git exercise | Repo structuring, `.gitignore`, GitHub Flow/CI setup, governance & learning templates | — | `Not started` |

> Allowed statuses: `Not started` | `Drafted` | `Approved` | `Published`

---

## Entry Template (For Each Verified Milestone)

```markdown
### <Milestone Name>
- **Completion date:** YYYY-MM-DD
- **Evidence & Git commits/PRs:** 
- **Personal contribution (owner):** 
- **AI-agent contribution:** 
- **Decisions & understanding owned by owner:** 
- **Lessons learned:** 
- **Story angle & opening hook:** 
- **LinkedIn post status:** Not started / Drafted / Approved / Published
- **Approved draft (if Drafted/Approved/Published):**
```
