# Project Transfer Exercises

**Purpose:** Prove that skills learned on StockPilot are genuinely yours by applying the *exact same engineering patterns* to completely unrelated domains outside StockPilot.

> **Rule:** Build transfer exercises inside [`learning/practice/`](./practice/) using small, clean, standalone examples. Do not copy StockPilot-specific business rules — transfer the underlying engineering pattern.

---

## Transfer Challenges (1 Per Major Capability)

### Transfer 1 — Immutable Ledger + Balance Projection → **SaaS API Credit Wallet**
- **StockPilot source concept:** Stock movement ledger + inventory balance projection.
- **New domain task:** Design a mini credit-wallet module (`GRANT`, `USAGE`, `REFUND`) where balances cannot go negative and corrections use compensating entries instead of editing history.
- **Success check:** Write tests proving concurrent deductions cannot overdraw and ledger sum always equals cached balance.

### Transfer 2 — Status Lifecycle + Human Approval → **Expense Reimbursement Workflow**
- **StockPilot source concept:** Recommendation → Human approval → Purchase Order → Partial receipt.
- **New domain task:** Implement an expense claim state machine (`DRAFT -> SUBMITTED -> APPROVED/REJECTED -> PAID`) with role checks (submitter cannot approve their own claim).
- **Success check:** Negative tests reject invalid transitions and self-approval.

### Transfer 3 — Idempotency + Webhook Verification → **Payment / Booking Webhook Handler**
- **StockPilot source concept:** WhatsApp supplier webhook signature verification + deduplication.
- **New domain task:** Build a small webhook endpoint in FastAPI or Django that verifies an HMAC signature, ignores duplicate `event_id`s safely, and rejects stale/replayed timestamps.
- **Success check:** Calling the endpoint twice with the same valid `event_id` processes once and returns `200 OK` safely.

### Transfer 4 — Deterministic Calculation + Explainability → **Subscription Churn / Capacity Alert Engine**
- **StockPilot source concept:** Deterministic reorder point + data-sufficiency guard + explanation object.
- **New domain task:** Build a pure Python calculator that estimates days-until-seat-limit for a SaaS team, returns `"insufficient_data"` when `< 7` days of history exist, and includes inputs/assumptions in the response.
- **Success check:** Same inputs always produce identical output and provenance version.

### Transfer 5 — Resilient UI States → **Clinic Appointment Queue View**
- **StockPilot source concept:** Accessible Next.js/React operational table with loading, empty, error, retry, and keyboard navigation.
- **New domain task:** Build a small React component displaying an appointment queue with filter search, loading skeleton, empty state, error retry banner, and keyboard-accessible action buttons.
