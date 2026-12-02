# AI/ML Strategy

**Status:** Draft; requires pilot data evaluation.

## Principle

AI exists only where it creates measurable decision value. Core inventory, purchasing, capacity and financial invariants remain deterministic and auditable. No LLM is allowed to invent or commit stock quantities.

## AI/ML components

1. Data-quality profiling: rules and statistical anomaly flags.
2. Demand forecasting: baseline seasonal-naive / moving-average methods, then compare statistical or ML models if enough data exists.
3. Supplier lead-time estimation: empirical distribution and robust statistics from ordered/promised/received dates.
4. Reorder calculation: deterministic policy using demand during lead time, safety stock, inventory position and constraints.
5. Capacity optimization: constraint checks / OR-Tools only when dimensions and capacity data are sufficiently complete.
6. OCR: assist with extracting invoice/PO fields; human confirms before posting.
7. LLM: optional natural-language explanation or mapping assistance using validated structured facts; no direct database writes.
8. RAG: defer until users need grounded search over business documents/policies and a maintained document corpus exists.

## Model governance

- Store model name/version, training data window, feature schema, run timestamp and evaluation metrics.
- Avoid training on one tenant's data for another tenant without explicit lawful basis, controls and consent/contractual review.
- Establish per-tenant data boundaries.
- Monitor drift and forecast errors.
- Provide fallback to baseline/manual policy.
- Show uncertainty and data sufficiency.
- Never claim model confidence is calibrated unless tested.

## Evaluation

Use time-based backtesting, not random train/test split for time series. Compare against naive and seasonal-naive baselines. Evaluate per SKU and aggregate. Report WAPE/MAE or appropriate metrics, with safeguards for zero-demand series. Track forecast bias and stockout outcomes as well as numerical error.

## Human oversight

Recommendations are advisory. User approval creates procurement intent. High-risk or low-evidence suggestions should be suppressed or marked “insufficient data”.

## AI, Software, and Human Responsibility Contract

| Actor | Responsibility | Strict Boundary |
|---|---|---|
| **AI** | Understand unstructured text/docs, extract candidate fields, match SKUs/suppliers, summarize anomalies, recommend & explain | Output is an **input**, never an authoritative transaction; confidence scores alone never authorize sensitive actions |
| **Deterministic Software** | Validate inputs/schemas, enforce permissions & tenant scope, compute availability/reservations, execute ACID transactions, record audit history | Only authorized application services mutate canonical data |
| **Human** | Verify physical reality, resolve exceptions/ambiguity, set policies, approve Level 3 sensitive actions (PO approvals, stock corrections, discrepancies) | Retains accountability; routine Level 1 tasks should not create unnecessary approval burden |

## Provider independence & measurable value gate

- **Lightweight provider boundary (no premature AI gateway):** Wrap LLM/OCR calls behind a small Python service/adapter interface (accepting structured inputs, enforcing timeouts/retries, validating responses with `Pydantic`, and recording `provider`, `model_version`, `token_usage`, and `estimated_cost` per tenant). Avoid introducing a heavy standalone AI gateway or speculative infrastructure unless multi-service traffic later justifies it.
- Keep deterministic/manual fallbacks working whenever any external AI provider is unavailable or over budget.
- Never use an LLM where deterministic rules, SQL queries, or simple statistical baselines are sufficient.
- Before approving any AI feature, document: (1) current manual process, (2) specific cognitive/repetitive pain, (3) why deterministic automation alone is insufficient, (4) AI contribution, (5) required context, (6) deterministic validation strategy, (7) uncertain/unavailable fallback, (8) automatic vs. (9) human-approved actions, and (10) measurable evaluation metrics (e.g., matching/extraction accuracy, human correction rate, time saved — never claimed before measurement).
