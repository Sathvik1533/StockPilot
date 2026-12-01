# Architecture Learnings

**Purpose:** Record *why* architectural decisions work, what trade-offs they carry, and when to choose differently in future systems.

---

## Core Architectural Principles Seen in StockPilot

1. **Modular Monolith Before Microservices**
   - **Core idea:** Keep clear module boundaries inside one deployable backend (`Django`) until real scale, team size, or independent deployment needs justify splitting.
   - **Why it transfers:** Prevents premature network latency, distributed transaction headaches, and DevOps overhead in early-stage products.
   - **Self-check question:** *When IS extracting a separate service (like StockPilot's FastAPI compute boundary) actually justified?*

2. **Single System of Record**
   - **Core idea:** `PostgreSQL` owns durable business truth; `Redis` is ephemeral cache/queue infrastructure.
   - **Why it transfers:** Knowing which store is authoritative prevents split-brain bugs and silent data loss after restarts.

3. **Explicit Ownership Boundaries**
   - **Core idea:** One layer owns canonical writes (`Django`), another owns stateless calculations (`FastAPI`), and orchestration tools (`n8n`) never bypass application authorization or write straight to core tables.
   - **Why it transfers:** Keeps security rules, validation, and audit logs in one enforced place.

4. **Human-in-the-Loop for High-Consequence Actions**
   - **Core idea:** Recommendations can be automated; irreversible financial or inventory commitments require explicit human approval in MVP.
   - **Why it transfers:** Essential for AI-assisted fintech, healthcare, procurement, and operations software.

---

## Architecture Reflection Template

```markdown
### [ARCH-XXX] <Architectural Decision or Trade-Off>
- **Context / Pressure:** What problem forced this choice?
- **Options compared:** 
- **Decision & why:** 
- **Hidden cost or risk:** 
- **When I would choose the opposite in a future project:** 
```
