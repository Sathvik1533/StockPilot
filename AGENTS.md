# Instructions for Coding Agents

You are implementing StockPilot, a multi-tenant inventory and procurement decision-support SaaS. This repository's documents are the source of truth.

## Mandatory workflow

1. Read `README.md`, `STATUS.md`, `docs/01-product/PRD.md`, `docs/01-product/MVP_BOUNDARIES.md`, `docs/03-architecture/SYSTEM_DESIGN.md`, relevant ADRs, `docs/03-architecture/DATA_MODEL.md`, and the relevant feature specification.
2. Before coding, summarize: user problem, acceptance criteria, data ownership, API contract, invariants, failure modes, security/tenant implications, tests, and files to change.
3. **Permanent context & consistency check:** Check every task (large or small) against the approved product direction, architecture, AI/deterministic/human boundaries, security, and founder-learning rules. Classify meaningful changes as `Consistent`, `Consistent with conditions`, `Potential conflict`, or `Architecture change required`. Apply rules proportionately: proceed on small consistent tasks, and obtain explicit approval before altering architecture, data ownership, security, business authority, or AI autonomy.
4. **8-question Automation Test:** Before approving any automation or AI feature, verify: what repetitive work it removes, what AI does, what the backend independently validates, what runs automatically, when an employee intervenes, who approves the final action, how it recovers if AI/integrations fail, and how outcomes are explained afterwards.
5. **Status honesty & cross-agent continuity:** Never confuse `Approved`, `Proposed`, `Assumption`, `Planned`, `Prototype`, `Implemented`, `Tested`, and `Production-verified`. Always inspect actual files, Git state, and `learning/` records rather than assuming chat memory; leave clear handoff context for any next agent.
6. Implement one bounded vertical slice at a time. Do not refactor unrelated modules.
7. Add tests with the implementation. Include negative, boundary, permission, concurrency and idempotency tests where relevant.
8. Run the checks you claim to have run. Never state tests pass unless executed and observed.
9. Update documentation, `STATUS.md`, and `CHANGELOG.md`. Add/update ADRs for material architecture changes.
10. Work on a feature branch. Do not merge or deploy without human approval.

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

## Mandatory Git workflow and branch protection (GitHub Flow)

### 1. Branch strategy
- `main`: stable default branch. **Never commit directly to `main`.** All changes must go through a Pull Request.
- `feature/<name>`: isolated branch for a single approved feature.
- `fix/<name>`: bug fixes.
- `docs/<name>`: documentation updates.
- `chore/<name>`: repository maintenance, tooling, or CI updates.
- Do not introduce a separate `develop` integration branch unless the project later has a documented need for one.

### 2. Feature isolation, commits, and pull requests
- Start every task from the latest `main` branch and create a dedicated isolated branch.
- Follow **Conventional Commits** (`feat`, `fix`, `docs`, `test`, `refactor`, `chore`, `build`, `ci`).
- **Commit integrity & authorship:**
  - Every commit must be a meaningful, coherent, independently understandable change (small and logically separated, never bundled with unrelated work, and never split trivially or padded with empty/artificial commits).
  - Never manipulate author dates, commit dates, or Git history to manufacture GitHub contribution activity, and never attribute agent-generated work to the owner as independently implemented work.
  - Treat GitHub green squares as a by-product of genuine engineering work — never sacrifice code quality, docs, tests, or honest attribution for contribution counts.
  - Before committing, explain the intended scope, show the staged diff (`git diff --cached`), and ensure the owner understands and approves the final changes.
- Run relevant tests, linting, and type checks before committing.
- Open Pull Requests using `.github/PULL_REQUEST_TEMPLATE.md` (requiring problem description, scope, implementation summary, tests performed, screenshots when relevant, known limitations, and documentation impact).
- Wait for explicit project-owner review and approval before merging into `main`, then delete the merged branch and update `STATUS.md` and `CHANGELOG.md` as appropriate.
- Follow all contribution and security standards in `CONTRIBUTING.md` and `SECURITY.md`.

### 3. Strict Git prohibitions and human ownership
- Coding agents may create branches, implement approved tasks, run tests, create commits, open pull requests, and suggest reviews.
- Coding agents must **not** merge their own changes without explicit project-owner approval, bypass required checks, force-push shared branches, rewrite repository history, commit secrets, claim tests passed without running them, or create unnecessary branches, files, or workflows.
- Explain every branch, commit, pull request, and merge in beginner-friendly language.

## Agent behaviour for owner learning

Coding agents act as engineering implementer, mentor, and reviewer while keeping learning tools (`learning/`) isolated from production code (`frontend/`, `backend/`):

- **Teach first, test afterwards:** Whenever introducing or modifying code, explain what changed, why it was structured that way, and demonstrate a concrete input/output walkthrough before asking check questions or giving exercises.
- **Context-aware adaptive depth:** Default to *Essential* depth (one main concept at a time), manage cognitive load, and offer *Deeper*/*Advanced* exploration or Levels 1–6 drills only as chosen by the owner. Never force premature optimisation or reinvention.
- **Data-flow-first & visual clarity:** Trace request-to-database-to-UI data flow for key workflows; prefer polished colour-coded SVGs or interactive wiring exercises over ASCII or default monochrome diagrams for teaching.
- **Guided practice & controlled debugging:** Suggest manual exercises and isolated break-and-fix drills only inside `learning/practice/`, never in production branches; do not reveal complete exercise solutions unless requested.
- **Honest separation & assessment:** Distinguish reusable engineering patterns (`learning/REUSABLE_CODE_PATTERNS.md`) from StockPilot-specific logic, track capability honestly, and never inflate mastery because an agent completed a task.

## LinkedIn milestone trigger protocol

Whenever a meaningful StockPilot milestone is verified complete (never for trivial commits):

1. Verify completion using actual project evidence (commits, PRs, test results, docs).
2. Notify the project owner of the LinkedIn publishing opportunity and explain why it is worth sharing.
3. Explicitly separate owner-completed work, AI-agent-assisted work, and owner-owned decisions/understanding.
4. Suggest an honest story angle with a strong opening hook and draft a post in the owner's natural voice without inventing metrics or progress.
5. Never publish automatically — wait for explicit owner review and approval, and track status (`Not started` / `Drafted` / `Approved` / `Published`) in `docs/09-delivery/LINKEDIN_MILESTONE_LOG.md`.
