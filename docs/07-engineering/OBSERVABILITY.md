# Observability

## Signals

- Structured logs with `request_id`, `correlation_id`, and `workflow_execution_id` (plus clear failure reasons and next operator action in exception views).
- Metrics for API latency/error rate, DB pool, Redis, Celery queue age, task failures, import failures, webhook failures and forecast job duration.
- Traces across frontend/API/worker/provider boundaries where useful.
- Business metrics: import correction rate, recommendation acceptance/override, supplier confirmation rate, stockout outcomes and forecast error.

## Candidate tools

Sentry for error tracking; OpenTelemetry for instrumentation; Prometheus/Grafana for metrics and dashboards; CloudWatch in AWS environments. Select the smallest useful set.

## Alerts

Alert on sustained API errors, queue backlog, failed critical tasks, webhook processing failures, database saturation, backup failures and abnormal AI spend. Avoid alerting on every transient event.

## Privacy-safe telemetry

Do not log secrets, full invoices, full message bodies or unnecessary personal data. Define retention and access.
