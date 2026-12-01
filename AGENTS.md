# Instructions for Coding Agents

You are implementing StockPilot, a multi-tenant inventory and procurement decision-support SaaS. This repository's documents are the source of truth.

## Mandatory workflow

1. Read `README.md`, `STATUS.md`, `docs/01-product/PRD.md`, `MVP_BOUNDARIES.md`, `docs/03-architecture/SYSTEM_DESIGN.md`, relevant ADRs, `docs/04-data-and-api/DATA_MODEL.md`, and the relevant feature specification.
2. Before coding, summarize: user problem, acceptance criteria, data ownership, API contract, invariants, failure modes, security/tenant implications, tests, and files to change.
3. If a requirement is ambiguous or conflicts with another document, stop and ask. Do not invent product policy.
4. Implement one bounded feature at a time. Do not refactor unrelated modules.
5. Add tests with the implementation. Include negative, boundary, permission, concurrency and idempotency tests where relevant.
6. Run the checks you claim to have run. Never state tests pass unless executed and observed.
7. Update documentation, `STATUS.md`, and `CHANGELOG.md`. Add/update ADRs for material architecture changes.
8. Work on a feature branch. Do not merge or deploy without human approval.

## Engineering constraints

- Start as a modular monolith. Do not create microservices solely for fashion or hypothetical scale.
- Django owns core business workflows and canonical transactional writes.
- FastAPI is for computational/integration workloads only when an independent service boundary is justified.
- PostgreSQL is the system of record. Redis is cache/queue infrastructure, not durable business truth.
- Celery executes asynchronous jobs. Use transactional outbox for reliable post-commit side effects.
- n8n may orchestrate non-critical external workflows; it must not own inventory, procurement, tenant authorization, or financial/business invariants.
- AI/LLM components must not autonomously post stock movements, approve purchase orders, or mutate canonical inventory.
- Numerical recommendations must be deterministic, versioned, explainable and reproducible from stored inputs.
- Human approval is required before a recommendation becomes a purchase order in the initial product.
- Tenant isolation must be enforced server-side on every business-data access.
- Use database transactions, constraints, idempotency and audit history for critical workflows.
- Do not add MongoDB, Cassandra, Kafka, Elasticsearch/OpenSearch or vector databases without a documented workload and ADR.

## Frontend constraints

- Use Next.js + TypeScript unless an approved ADR changes this.
- Use the existing design tokens and component conventions.
- shadcn/ui is the accessible component foundation; Motion, Aceternity UI and Magic UI are selective enhancements, not competing foundations.
- 3D must communicate warehouse state or product value. Provide a useful 2D fallback and respect reduced-motion preferences.
- Never fabricate customer logos, testimonials, metrics, integrations or product capabilities.
- Every important screen needs loading, empty, error, success, disabled and focus states.
- Test responsive layouts and keyboard flows.

## Security and privacy

- Never put secrets in frontend bundles or `NEXT_PUBLIC_*` variables.
- Never paste real customer records, credentials, API keys or private source into public AI tools.
- Validate and authorize on the server. Treat uploaded files, OCR output, LLM output and webhook payloads as untrusted.
- Verify webhook signatures, deduplicate events and protect against replay.
- Use least privilege and private object storage.
- Log identifiers and outcomes, not unnecessary personal or commercial data.

## Definition of done

A feature is done only when acceptance criteria are met, tests are added and run, tenant/security behaviour is checked, error/empty/loading states exist, API/docs are updated, observability is sufficient, and the change is recorded.

## Product context, communication, and decision governance

### Product purpose and confirmed foundation
- **Product purpose:** StockPilot helps Indian MSMEs — starting with textile and fabric wholesalers and distributors — decide **what to reorder, how much, and when**, while accounting for uncertain demand, supplier lead times, and physical warehouse storage constraints.
- **Confirmed technology and scope choices** (per `docs/01-product/FOUNDATION_DECISIONS.md`):
  - **Backend:** Django + Django REST Framework (DRF) for core business workflows and canonical writes; FastAPI selectively for stateless, versioned intelligence/compute endpoints.
  - **Architecture:** Modular monolith with selectively extracted services; PostgreSQL as the system of record; Redis + Celery for async jobs/caching; optional n8n only for non-critical external orchestration.
  - **Frontend:** Next.js + TypeScript + Tailwind CSS + shadcn/ui (with Motion, Aceternity UI, Magic UI used selectively, and a lazy-loaded 3D warehouse view with a 2D fallback).
  - **Integrations:** WhatsApp for supplier purchase-order confirmations and delivery updates (with verified webhooks, deduplication, and manual fallback).
  - **Build approach:** Build StockPilot as our own product using selected open-source components rather than blindly forking an ERP.
- **Why deterministic, explainable calculations matter:** Reorder points, order quantities, lead-time estimates, and warehouse capacity checks directly affect real cash flow and stock availability. Calculations must remain deterministic, versioned, and explainable from stored inputs so business owners can verify every recommendation and audit every stock movement.

### Communication and approval rules
- **Beginner-friendly explanations:** Explain technical decisions, trade-offs, data flows, and architectural changes in clear, beginner-friendly language (avoiding unexplained jargon) so non-specialist stakeholders can follow and review every choice.
- **Approval before architecture or foundation changes:** Do not change confirmed product foundation decisions (`docs/01-product/FOUNDATION_DECISIONS.md`) or established architecture decisions (`docs/03-architecture/ARCHITECTURE_DECISIONS.md`, `docs/03-architecture/SYSTEM_DESIGN.md`) without first explaining the reason, documenting alternatives in an ADR (`docs/templates/ADR_TEMPLATE.md`), and obtaining explicit human approval.

## Mandatory Git workflow and branch protection

### 1. Branch strategy
- `main`: stable and approved code only (protected branch).
- `develop`: integration branch where approved features are combined.
- `feature/<feature-name>`: isolated development for a single approved feature.
- `fix/<issue-name>`: bug fixes.
- `hotfix/<issue-name>`: urgent production fixes.
- `release/<version>`: release preparation and testing when needed.

### 2. Feature isolation and pull requests
- Never commit application implementation directly to `main` or `develop`.
- For every independently implementable feature:
  1. Start from the latest `develop` branch and pull the latest changes.
  2. Create a dedicated `feature/<feature-name>` branch and implement only that approved feature scope.
  3. Run relevant tests, linting, and type checks, and review `git diff` before committing.
  4. Commit with clear messages, push the feature branch, and open a pull request targeting `develop`.
  5. Wait for explicit human review and approval before merging.
- Every pull request must include: feature description, problem solved, files changed, technical implementation summary, tests executed and results, screenshots (for UI changes), known limitations, and documentation updates if required.
- After human approval: merge into `develop`, verify integration build and tests, delete the merged feature branch, and update `STATUS.md` and `CHANGELOG.md` as appropriate.
- Only merge `develop` into `main` (directly or via `release/<version>`) when a release is reviewed and approved.

### 3. Strict Git prohibitions and beginner-friendly guidance
- Never make feature changes directly on `main`, bypass required reviews, force-push shared branches, overwrite/discard another feature's work, merge failing/unreviewed changes, create overlapping branches for the same feature without a clear reason, self-approve PRs, or claim completion without tests and review.
- Explain every branch, commit, pull request, and merge in beginner-friendly language, and obtain explicit project-owner approval before merging PRs.

## Agent behaviour for owner learning

Coding agents must support the project owner's engineering growth alongside implementation using the reusable learning system in `learning/`:

- Explain relevant concepts before implementation when requested.
- Explain modified files, execution flow, important functions, classes, and dependencies after implementation.
- Suggest small manual coding exercises in `learning/CODING_EXERCISES.md` and `learning/practice/` aligned with the 9-step learning methodology.
- Provide controlled debugging practice bugs only inside isolated examples in `learning/practice/`, never inside stable `frontend/` or `backend/` application code.
- Ask conceptual questions to check understanding, and do not automatically reveal complete exercise solutions unless the owner requests them.
- Clearly distinguish reusable engineering patterns (`learning/REUSABLE_CODE_PATTERNS.md`) from StockPilot-specific business logic.
