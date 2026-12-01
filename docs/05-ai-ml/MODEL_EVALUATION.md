# Model Evaluation and Monitoring

## Forecast metrics

- MAE: average absolute error in business units.
- WAPE: aggregate absolute error divided by aggregate actual demand; define handling for zero denominator.
- Bias: whether forecasts systematically over/under predict.
- Service impact: stockout frequency and excess inventory, interpreted with confounders.

MAPE is unsuitable when actual demand can be zero or near zero; do not use it alone.

## Backtesting

Use rolling-origin/time-series splits. Keep future data out of training and feature generation. Compare against simple baselines. Report results by SKU class and demand pattern, not only a single aggregate score.

## Lead-time metrics

Track median and upper quantiles, sample count, missing promised dates, supplier-specific data quality and on-time rate against a defined promised-date policy.

## Monitoring

- Forecast error by SKU and segment.
- Bias drift.
- Recommendation acceptance/override.
- Stockout and excess-stock outcomes.
- Missing/late data.
- Model execution failures and latency.
- Cost per run if external inference is used.

## Release gate

No model is promoted because it appears sophisticated. It must outperform or provide a clear operational benefit over a baseline on held-out time periods and pass business review.
