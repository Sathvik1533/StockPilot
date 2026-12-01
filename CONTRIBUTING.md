# Contributing to StockPilot

These guidelines apply equally to **human contributors** and **AI coding agents**.

StockPilot's specifications live in [`README.md`](./README.md), [`STATUS.md`](./STATUS.md), [`AGENTS.md`](./AGENTS.md), and [`docs/`](./docs/DOCUMENT_INDEX.md). Read the relevant documents before proposing or writing code.

---

## 1. GitHub Flow Branch Strategy

- `main` is the stable default branch. **Never commit directly to `main`.**
- Branch directly from the latest `main`:
  - `feature/<name>` — new features
  - `fix/<name>` — bug fixes
  - `docs/<name>` — documentation updates
  - `chore/<name>` — maintenance, tooling, or CI updates
- Keep each independently implementable feature on its own isolated branch.
- Never force-push shared branches or rewrite shared repository history.
- Every change to `main` must go through a Pull Request and receive **explicit project-owner approval** before merging.

---

## 2. Commit Conventions

Use **Conventional Commits**:

```text
<type>(<optional-scope>): <imperative summary>
```

Common types: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`, `ci`.

Examples:
- `feat(inventory): add product creation`
- `fix(procurement): prevent duplicate stock receipts`
- `docs(architecture): document API boundaries`
- `test(inventory): add stock validation tests`
- `refactor(suppliers): separate lead-time calculations`
- `ci: add frontend validation workflow`

Keep commits logical, focused, and easy to review. Do not create artificial or empty commits.

---

## 3. Coding & Agent Expectations

- Follow all engineering, frontend, and security rules in [`AGENTS.md`](./AGENTS.md).
- Do not change confirmed product foundation decisions ([`docs/01-product/FOUNDATION_DECISIONS.md`](./docs/01-product/FOUNDATION_DECISIONS.md)) or architecture decisions ([`docs/03-architecture/ARCHITECTURE_DECISIONS.md`](./docs/03-architecture/ARCHITECTURE_DECISIONS.md)) without owner approval and an ADR.
- Run relevant tests, linting, and type checks before opening or updating a PR. Never claim checks passed without executing them.
- **Human ownership:** Coding agents may create branches, implement approved tasks, run tests, create commits, open pull requests, and suggest reviews. Coding agents must **not** merge PRs, bypass required checks, commit secrets, or introduce unrequested files/workflows.
- Explain technical decisions, branches, commits, and PR changes in clear, beginner-friendly language.

---

## 4. Pull Request Requirements

Use [`.github/PULL_REQUEST_TEMPLATE.md`](./.github/PULL_REQUEST_TEMPLATE.md) for every PR. Include problem description, scope, implementation summary, tests performed, screenshots (for UI changes), known limitations, and documentation impact.
