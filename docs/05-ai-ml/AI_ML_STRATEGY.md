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
