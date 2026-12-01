# Coding Exercises

**Purpose:** Hands-on manual coding exercises that build real implementation fluency alongside StockPilot milestones.

> [!IMPORTANT]
> **Rules for Coding Agents:**
> 1. Do **not** automatically provide complete answers or working solutions to these exercises unless the project owner explicitly asks for a hint or review.
> 2. Before the owner writes an exercise, ask them to **predict** what the code should do.
> 3. Keep all practice code inside [`learning/practice/`](./practice/) — never modify stable application code for practice drills.

---

## How Each Exercise Works

For any exercise below:
1. Read the goal and write a 3-sentence **prediction** first.
2. Write the code manually inside `learning/practice/<LanguageOrFramework>/`.
3. Write at least one **test** (including an invalid/edge input).
4. Run your code and test yourself in the terminal.
5. Compare your approach with how StockPilot implements the corresponding pattern.
6. Log what you learned in [`MY_LEARNING_LOG.md`](./MY_LEARNING_LOG.md).

---

## Exercise Track by Topic

### 1. Git (`learning/practice/Git/`)
- **EX-GIT-01:** Create a scratch practice repo inside `learning/practice/Git/`, create a `feature/note-test` branch, edit a file, inspect `git diff`, commit, and practice switching branches.
- **EX-GIT-02:** Simulate two branches editing the same line of a practice file, trigger a merge conflict intentionally, and resolve it manually.

### 2. Python (`learning/practice/Python/`)
- **EX-PY-01:** Write a pure function `calculate_reorder_point(avg_daily_demand, lead_time_days, safety_stock)` with type hints, input validation (reject negative numbers), and deterministic rounding.
- **EX-PY-02:** Write a small immutable ledger class in memory (`append_movement`, `current_balance`) where corrections require a new reversing movement rather than editing past entries.

### 3. SQL (`learning/practice/SQL/`)
- **EX-SQL-01:** Design two small tables (`products`, `stock_movements`) with foreign keys and `CHECK` constraints, then write a `SUM` query that computes current stock per SKU per tenant.
- **EX-SQL-02:** Write a query demonstrating why missing a `WHERE tenant_id = ...` filter leaks cross-tenant rows, and fix it with an index-friendly composite condition.

### 4. Django & DRF (`learning/practice/Django/`)
- **EX-DJ-01:** In an isolated practice module, model a `Supplier` and `PurchaseOrder` with a status transition check (e.g., cannot jump from `DRAFT` directly to `RECEIVED`).
- **EX-DJ-02:** Write a DRF serializer that validates positive quantities and rejects duplicate `idempotency_key` submissions.

### 5. FastAPI (`learning/practice/FastAPI/`)
- **EX-FA-01:** Build a tiny stateless FastAPI endpoint (`POST /estimate-lead-time`) using Pydantic models that returns mean lead time, sample size, and an `"insufficient_data"` warning when fewer than 3 samples exist.

### 6. TypeScript (`learning/practice/TypeScript/`)
- **EX-TS-01:** Define discriminated union types for an async API state (`idle | loading | error | success`) and write a helper that formats stock status badges safely without `any`.

### 7. React (`learning/practice/React/`)
- **EX-FE-01:** Build a small practice component displaying a reorder alert table with loading, empty, error, and retry states plus keyboard-accessible filtering.

### 8. Testing (`learning/practice/Testing/`)
- **EX-TST-01:** Take `EX-PY-01` and write pytest unit tests covering: normal values, zero demand, negative lead time (raises error), and floating-point boundary rounding.
- **EX-TST-02:** Write an idempotency test proving that calling a practice "receive items" function twice with the same `request_id` only increases stock once.
