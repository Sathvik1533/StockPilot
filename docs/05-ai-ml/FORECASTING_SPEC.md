# Demand Forecasting Specification

**Status:** Draft baseline.

## Inputs

- SKU and location.
- Historical sales/consumption quantities and dates.
- Returns/cancellations where relevant.
- Stockout periods or availability flags where known.
- Calendar/seasonality features only when justified.
- Promotions/events/weather only if data is reliable and adds validated lift.

## Data checks

- Normalize timezone, date granularity and units.
- Detect duplicate transactions.
- Separate returns from demand according to documented policy.
- Identify stockout-censored periods; low sales during stockout may not represent low demand.
- Flag missing intervals, outliers and one-off bulk orders.
- Require sufficient history for seasonal methods; otherwise use baseline or manual policy.

## Model ladder

1. User-maintained reorder/min-max policy.
2. Moving average / exponential smoothing baseline.
3. Seasonal naive where recurring cycles are supported.
4. Statsmodels methods where history is sufficient.
5. Gradient boosting/LightGBM with engineered features only after backtesting proves improvement.
6. Intermittent-demand methods for sparse/irregular SKUs if the chosen vertical needs them.

Do not choose a complex model by default. Select per SKU/group based on rolling-origin backtesting and business impact.

## Outputs

- Forecast horizon and bucket.
- Predicted demand.
- Prediction interval where supported.
- Model/version.
- Data coverage and quality flags.
- Baseline comparison.
- Evaluation metrics and timestamp.

## Acceptance

A model is eligible for production recommendations only if it beats or is operationally preferable to the selected baseline on a documented backtest, with no unacceptable bias or instability. Thresholds are to be agreed after sample data is available.
