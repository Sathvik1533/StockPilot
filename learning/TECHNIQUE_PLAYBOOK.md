# Engineering Technique Playbook

**Purpose:** Repeatable, framework-independent methods for reading code, debugging, testing, reviewing AI agent output, and shipping safely.

---

## 1. Reading an Unfamiliar Codebase
1. Start with the entry points: routes/URLs (`urls.py`, `app/` pages), models/schemas, and tests.
2. Trace one single user action end to end (Button click → API call → Serializer/Validator → Service/Transaction → Database → Response).
3. Ignore helper boilerplate on the first pass; map **inputs, outputs, and state mutations** first.

## 2. Tracing Execution Flow
- Write down the chain as arrows:
  `UI Form -> POST /api/v1/... -> Permission Check -> Validation -> DB Transaction -> Outbox Event -> UI State Update`
- At each arrow, ask: *"What happens if this step receives bad data, times out, or runs twice?"*

## 3. Reading Stack Traces Effectively
1. Do not panic at 40 lines of traceback.
2. Read the **bottom line first** (the exception type and message).
3. Scan upward for the **first file inside your own project** (skip framework internals initially).
4. Inspect the exact line number and check what variables were `None`, wrong type, or unexpected shape.

## 4. Reviewing an AI Agent's Pull Request
Before approving any agent PR, check:
- **Scope:** Did the agent touch unrelated files?
- **Contracts:** Do types, API shapes, and DB constraints match the docs?
- **Tenant & Auth:** Is tenant scoping and role checking enforced on the server?
- **Tests:** Are there *negative*, *boundary*, and *duplicate/concurrency* tests — not just one happy-path test?
- **Explainability:** Can you explain *why* each changed file exists?

## 5. Designing Tests Systematically
For every important function or endpoint, test 5 categories:
1. **Happy path** (valid input works).
2. **Boundary** (0, max value, empty list, exact threshold).
3. **Negative / Invalid** (negative qty, missing field, invalid state transition).
4. **Permission / Tenant isolation** (user A cannot read/mutate tenant B).
5. **Idempotency / Concurrency** (retrying the same request does not duplicate side effects).
