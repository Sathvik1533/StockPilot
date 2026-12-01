# Debugging Diary

**Purpose:** Build systematic debugging habits by recording real errors and controlled practice bugs — never random trial-and-error guessing.

> [!CAUTION]
> **Controlled Debugging Rule:** Practice bugs created by coding agents for training must live **only** inside [`learning/practice/`](./practice/). Never introduce intentional bugs into StockPilot's main `frontend/` or `backend/` application code.

---

## Controlled Debugging Workflow

1. **Reproduce reliably:** Record the exact command, input, or request that triggers the bug.
2. **Read the full error / stack trace:** Start at the root error message and the exact file + line number.
3. **Form a hypothesis first:** Write down *what you think is wrong and why* before editing code.
4. **Inspect state / isolate:** Print or inspect inputs, types, SQL queries, or network payloads.
5. **Fix cleanly:** Make the smallest accurate change.
6. **Verify + write a regression test:** Confirm the bug cannot silently return.
7. **Extract the lesson:** Ask how to spot or prevent this class of bug in future projects.

---

## Debugging Entry Template

```markdown
### [BUG-XXX] <Short Bug Title>

- **Date:** YYYY-MM-DD
- **Location:** (e.g., `learning/practice/Python/...`)
- **Type:** Real bug / Controlled practice bug
- **Symptom / Error message:** 
- **How to reproduce:** 
- **My initial hypothesis (before checking):** 
- **Actual root cause:** 
- **Fix applied:** 
- **Regression test added:** 
- **Prevention rule for future projects:** 
```

---

## Starter Practice Drills (Ask an Agent to Set Up in `learning/practice/`)

- **DBG-01 (Python):** Off-by-one or floating-point rounding bug in a practice safety-stock calculation.
- **DBG-02 (SQL):** Silent `NULL` propagation when aggregating empty movement history (`COALESCE` missing).
- **DBG-03 (Django/API):** Missing transaction rollback leaving partial state when the second step raises an exception.
- **DBG-04 (TypeScript/React):** Stale state or unhandled rejected promise leaving a loading spinner stuck forever.
