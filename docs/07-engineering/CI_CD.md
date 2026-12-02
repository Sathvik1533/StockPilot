# CI/CD Strategy

## Pull request pipeline

1. Install pinned dependencies.
2. Ruff lint/format checks and Python type checks.
3. Django system checks and migration consistency checks.
4. Backend unit/integration tests.
5. Frontend lint, type check and production build.
6. Security/dependency scanning.
7. Docker image build.
8. Optional contract and Playwright smoke tests.

## Deployment pipeline

- Build immutable images and tag with commit SHA.
- Push to registry.
- Deploy staging.
- Run health checks and smoke/E2E tests.
- Require human approval for production.
- Apply backward-compatible migrations.
- Deploy application/worker versions (use feature flags or controlled rollout where helpful for risky workflows).
- Verify health and key metrics.
- Roll back application version if necessary; database rollback requires a separately planned safe migration strategy.

## Environments

Local, CI, staging and production must have separate credentials and data. Production secrets are environment-scoped and never stored in Git.

## Candidate stack

GitHub Actions, Docker, container registry, AWS ECS Fargate or an appropriately sized alternative. Avoid committing to expensive infrastructure before workload and budget are known.
