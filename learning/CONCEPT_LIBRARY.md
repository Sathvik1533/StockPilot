# Engineering Concept Library

**Purpose:** A personal, plain-English reference of reusable software engineering concepts learned while building StockPilot and practising in `learning/practice/`.

> **How to use this file:** Write explanations in your own words *after* tracing code or completing an exercise. Ask an agent to quiz you or check your mental model — never copy-paste textbook definitions you cannot explain aloud.

---

## Concept Entry Template

```markdown
### <Concept Name>
- **Category:** Python / Django / FastAPI / TypeScript / React / SQL / Testing / Git / Architecture
- **Mastery level (0–5):** 
- **Plain-English explanation:** 
- **Why it exists (problem it solves):** 
- **Mental model / analogy:** 
- **Where seen in StockPilot:** (file or module reference)
- **Where it transfers to other projects:** 
- **Self-test question (answer without AI):** 
```

---

## Core Concepts Checklist (Fill In As You Learn)

### Git & Workflow
- **Branch isolation (`main` / `develop` / `feature/*`)** — *Mastery: [ ]/5* — Self-test: Why shouldn't an agent commit experimental work directly to `main`?
- **Staging area vs. working tree vs. commit history** — *Mastery: [ ]/5* — Self-test: What does `git diff` show compared to `git diff --cached`?
- **Pull request & merge vs. rebase** — *Mastery: [ ]/5* — Self-test: What information must a reviewer see before approving a PR?

### Python & Backend Foundations
- **Virtual environments & dependency locking** — *Mastery: [ ]/5* — Self-test: Why do we keep `.venv/` out of Git?
- **Type hints & Pydantic / serializer validation** — *Mastery: [ ]/5* — Self-test: Why must untrusted input be validated on the server even if the frontend validates it?
- **Pure deterministic functions vs. side effects** — *Mastery: [ ]/5* — Self-test: Why should reorder math be a pure function separate from database writes?

### Django, DRF & PostgreSQL
- **Database transactions & atomicity (`atomic()`)** — *Mastery: [ ]/5* — Self-test: What happens if a purchase-order receipt updates balance without saving the movement ledger?
- **Immutable ledger + derived projection** — *Mastery: [ ]/5* — Self-test: Why do we record reversing entries instead of deleting past stock rows?
- **Tenant isolation (server-side scoping)** — *Mastery: [ ]/5* — Self-test: Why is filtering by `organization_id` in the URL alone unsafe?
- **Idempotency keys** — *Mastery: [ ]/5* — Self-test: How do you stop a retried webhook or double-click from receiving stock twice?

### FastAPI & Async Jobs
- **Stateless compute boundary** — *Mastery: [ ]/5* — Self-test: What does Django own versus what does FastAPI compute?
- **Task queues & transactional outbox** — *Mastery: [ ]/5* — Self-test: What breaks if you enqueue a Celery task before the database transaction commits?

### TypeScript, React & Next.js
- **Server vs. Client components** — *Mastery: [ ]/5* — Self-test: Why must secrets never appear in `NEXT_PUBLIC_*` variables?
- **UI state completeness (loading / empty / error / success / disabled)** — *Mastery: [ ]/5* — Self-test: What happens to user trust when an API fails silently?

### Testing & Reliability
- **Unit vs. integration vs. negative/boundary tests** — *Mastery: [ ]/5* — Self-test: Give two negative test cases for a "Receive Purchase Order" endpoint.
