# Operations Runbook

## Health checks

- Django liveness/readiness.
- FastAPI health if deployed.
- PostgreSQL connectivity.
- Redis connectivity.
- Celery worker heartbeat and queue age.
- Object storage read/write.
- Provider integration status.

## Common incidents

### Forecast jobs stuck
1. Check queue age and worker health.
2. Inspect task error and correlation ID.
3. Check database and intelligence service.
4. Retry only after confirming task idempotency.
5. Notify user if a result is stale.

### WhatsApp webhook failures
1. Check signature verification and provider status.
2. Inspect event ID and processing record.
3. Confirm duplicate/replay handling.
4. Retry transient failures; dead-letter permanent failures.
5. Use manual supplier contact fallback.

### Stock balance discrepancy
1. Stop automated reconciliation writes.
2. Compare balance projection with movement ledger.
3. Identify missing/duplicate movements.
4. Correct through approved adjustment/reversal movement.
5. Record audit event and root cause.

### Database restore
1. Declare incident and freeze writes if required.
2. Select known-good backup/PITR point.
3. Restore to isolated environment.
4. Validate schema, row counts and tenant integrity.
5. Obtain approval before production cutover.
6. Document data-loss window and recovery time.

## Operational principle

Never manually edit production database balances to “fix” stock. Use domain workflows and auditable movement records.
