# Security Policy

StockPilot is a multi-tenant inventory and procurement decision-support SaaS. Security and tenant isolation are mandatory across every layer.

For detailed architectural controls and data-handling policies, see:
- [`docs/03-architecture/SECURITY_ARCHITECTURE.md`](./docs/03-architecture/SECURITY_ARCHITECTURE.md)
- [`docs/08-operations/PRIVACY_AND_DATA_POLICY.md`](./docs/08-operations/PRIVACY_AND_DATA_POLICY.md)

---

## Reporting a Vulnerability

- **Do not open a public GitHub issue** for suspected security vulnerabilities, credential leaks, or tenant-isolation bypasses.
- Report findings privately to the **StockPilot Project Owner** (via GitHub Private Vulnerability Reporting once enabled on the repository, or direct private contact with the owner).
- Include:
  - A clear description of the vulnerability and affected files/endpoints.
  - Steps to reproduce (using synthetic test data only — never real customer records).
  - Potential impact and any suggested remediation.

---

## Repository Security Hygiene

Contributors and AI coding agents must follow these rules at all times:

1. **No secrets in Git:** Never commit `.env` files, API keys, webhook secrets, database passwords, private keys, or cloud credentials. Keep `.env.example` files strictly limited to placeholder values.
2. **No frontend secret leakage:** Never expose private tokens or secrets in frontend bundles or `NEXT_PUBLIC_*` environment variables.
3. **Server-side authorization & tenant isolation:** Always enforce authentication, role checks, and tenant scoping on the backend server.
4. **Untrusted input:** Treat CSV/XLSX imports, uploaded files, webhook payloads, OCR output, and LLM output as untrusted until validated and verified (including webhook signatures and replay protection).
5. **No autonomous AI mutations:** AI/LLM components must never autonomously post inventory movements or approve/send purchase orders.
6. **No local data artifacts:** Never commit local SQLite/PostgreSQL database dumps, customer spreadsheets, logs, or build outputs.
