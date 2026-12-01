# StockPilot — Founder Development, Agent Orchestration and Project Ownership Framework

**Document type:** Personal development and project governance  
**Owner:** StockPilot Project Owner  
**Version:** 1.0.0  
**Status:** Initial framework  
**Purpose:** Ensure that the project owner develops genuine product, engineering, architectural and implementation knowledge while using multiple AI coding agents.

---

# 1. Why This Document Exists

StockPilot will be developed with assistance from multiple AI coding agents, models and agentic development environments.

Different agents may perform different responsibilities:

- Antigravity with Hydrogen for repository setup and selected implementation tasks.
- Kiro for specification-driven development and structured implementation.
- OpenCode for open-source agentic coding workflows.
- Cline or other agents for focused implementation, debugging and code review.
- Other open-weight models for specialised tasks.

The project owner must not become a passive coordinator who simply forwards prompts between agents.

The objective is to develop StockPilot while becoming increasingly capable of understanding, explaining, reviewing, testing and independently modifying the application.

**The project is developed with AI assistance, but product direction, engineering decisions, validation and ownership remain with the project owner.**

# 2. The Five Dimensions of Personal Ownership

Every development milestone must evaluate the project owner's progress across five dimensions.

## 2.1 Product ownership

The owner must understand:

- What problem the feature solves.
- Which user needs it addresses.
- Why it belongs in StockPilot.
- What the expected user workflow is.
- What is included and excluded from its scope.
- How success will be evaluated.

Evidence:
- Approved feature specifications.
- Product decisions.
- User workflow diagrams.
- Feedback prioritisation.
- Acceptance criteria.

## 2.2 Technical understanding

The owner must understand:

- Which frontend components implement the feature.
- Which backend modules handle the business logic.
- Which APIs are involved.
- Which database entities are involved.
- How data flows through the system.
- What happens when operations fail.

Evidence:
- Ability to explain the implementation without relying on an agent.
- Ability to trace a request from frontend to database.
- Ability to identify the important source files.
- Ability to explain error handling and tests.

## 2.3 Practical coding ability

The owner must progressively develop the ability to:

- Read existing source code.
- Understand functions, classes and components.
- Modify small pieces of code.
- Write basic API endpoints.
- Write database queries.
- Build and modify frontend components.
- Debug errors.
- Write and execute tests.
- Use Git confidently.

Evidence:
- Personally completed coding exercises.
- Independently modified features.
- Personally written tests.
- Debugging records.
- Git commits containing meaningful owner-authored changes.

## 2.4 Architecture and engineering judgment

The owner must understand:

- Why technologies were selected.
- Why a particular module owns a responsibility.
- How services communicate.
- Why database relationships exist.
- What trade-offs were considered.
- Which changes could affect other modules.
- When an architecture change is justified.

Evidence:
- Approved architecture decisions.
- Architecture Decision Records.
- Technical trade-off explanations.
- Independent code-review observations.

## 2.5 Quality and product validation

The owner must personally verify:

- Functional correctness.
- User experience.
- Data integrity.
- Security boundaries.
- Business calculations.
- Performance expectations.
- Error handling.
- Complete user workflows.

Evidence:
- Test results.
- Manual testing records.
- Bug reports.
- Acceptance checklists.
- Demonstration records.

# 3. AI Agent Allocation and Responsibility Matrix

The project owner may allocate work to different agents according to their capabilities.

Agent selection is flexible. No individual tool should become a permanent architectural dependency.

| Responsibility | Possible agent | Project owner's responsibility |
|---|---|---|
| Initial repository setup | Antigravity / Hydrogen | Verify repository and Git configuration |
| Documentation organisation | Antigravity / Hydrogen | Check integrity and consistency |
| Specification refinement | Kiro | Approve requirements and acceptance criteria |
| Frontend implementation | OpenCode / Kiro / Antigravity | Review UX and understand components |
| Backend implementation | OpenCode / Antigravity | Understand business logic and APIs |
| Database implementation | Coding agent selected for task | Review entities, relationships and migrations |
| AI/ML implementation | Suitable coding agent | Understand formulas, evaluation and limitations |
| Testing | Coding agent and test tools | Verify results and add edge cases |
| Security review | Independent capable reviewer | Understand findings and approve remediation |
| Code review | Separate agent where useful | Make final review and merge decision |
| Documentation updates | Any approved agent | Check accuracy and approve changes |

## Agent assignment register

Maintain an evolving register:

| Task ID | Task | Assigned agent | Model | Branch | Owner approval |
|---|---|---|---|---|---|
| SETUP-001 | Initial repository setup | Antigravity | Hydrogen | setup branch or approved setup commit | Pending |
| SPEC-001 | Specification audit | Kiro | Selected model | feature/spec branch | Pending |
| FE-001 | Frontend foundation | To be assigned | To be recorded | feature/frontend-foundation | Pending |
| BE-001 | Backend foundation | To be assigned | To be recorded | feature/backend-foundation | Pending |

Record the actual model and tool version used where practical. Do not assume that every task must use the same agent.

# 4. Mandatory Owner-in-the-Loop Workflow

No feature is considered complete merely because an agent reports success.

Every feature must follow this lifecycle.

### Stage 1 — Understand

Before implementation, the owner must be able to explain:

- The feature's purpose.
- The user workflow.
- The expected behaviour.
- The relevant specifications.
- The feature's dependencies.

### Stage 2 — Approve

The owner reviews and approves:

- Feature scope.
- Technical approach.
- Data changes.
- API changes.
- Acceptance criteria.

### Stage 3 — Delegate

The owner assigns the task to an agent.

The task must include:
- Objective.
- Scope.
- Relevant documents.
- Constraints.
- Expected output.
- Test requirements.

### Stage 4 — Observe

The agent implements the feature in an isolated Git branch.

The owner tracks:
- Files changed.
- Dependencies added.
- Database changes.
- API changes.
- Tests executed.
- Technical decisions.

### Stage 5 — Understand

The owner asks the agent to explain the implementation.

The owner must independently trace the important execution path.

### Stage 6 — Verify

The owner runs or reviews:

- Automated tests.
- Manual workflows.
- Negative scenarios.
- Boundary conditions.
- Error handling.
- Relevant security checks.

### Stage 7 — Review and merge

The owner reviews the pull request and makes the merge decision.

No agent should independently approve and merge its own feature without owner approval.

### Stage 8 — Record learning

The owner updates the personal learning log and records important decisions.

# 5. What the Owner Must Personally Code

AI assistance is allowed. However, the owner should progressively develop practical implementation ability.

The following is the minimum recommended coding participation.

## Level 1 — Development foundations

The owner personally performs:

- Create and clone a Git repository.
- Create and switch branches.
- Inspect Git differences.
- Resolve a simple merge conflict with guidance.
- Run frontend and backend applications.
- Configure environment variables.
- Read terminal errors.
- Execute tests.

## Level 2 — Frontend

The owner personally implements or modifies:

- A simple React component.
- A form with validation.
- A table displaying API data.
- A search or filtering interaction.
- A loading and error state.
- A responsive layout adjustment.

## Level 3 — Backend

The owner personally implements or modifies:

- A simple Django model.
- A serializer.
- A DRF API endpoint.
- Basic input validation.
- A database query.
- An API test.

## Level 4 — Business logic

The owner personally works through:

- Stock quantity calculations.
- Stock movement logic.
- Reorder point calculations.
- Safety stock calculations.
- Purchase order status transitions.
- Supplier lead-time calculations.

The owner should write at least one small implementation of an important business calculation independently, even if the production implementation is later reviewed or improved by an agent.

## Level 5 — Testing and debugging

The owner personally:

- Writes a unit test.
- Creates an edge-case test.
- Reproduces a bug.
- Reads a stack trace.
- Identifies the responsible code.
- Verifies the correction.
- Checks that existing tests still pass.

The goal is not to write a predetermined percentage of the source code.

The goal is to become independently capable of understanding and modifying the system.

# 6. Personal Development Evaluation

Evaluate personal progress at the end of each milestone.

Use the following scale:

| Score | Meaning |
|---|---|
| 0 | No understanding |
| 1 | Recognises the concept |
| 2 | Can explain it with assistance |
| 3 | Can explain it independently |
| 4 | Can implement or modify it with limited assistance |
| 5 | Can independently implement, debug and evaluate it |

Evaluate these categories:

| Category | Target before first presentation |
|---|---:|
| Product understanding | 4 |
| Git and development workflow | 4 |
| Frontend fundamentals | 3 |
| Backend fundamentals | 3 |
| Database understanding | 3 |
| API understanding | 3 |
| Business logic | 4 |
| Testing and debugging | 3 |
| Architecture understanding | 3 |
| Demonstration and explanation | 4 |

These are learning targets, not a requirement to become an expert in every area before presenting the MVP.

# 7. Milestone-by-Milestone Learning and Ownership Plan

## Milestone 0 — Repository and development setup

Personal objectives:

- Understand Git and GitHub.
- Understand branches and pull requests.
- Understand project organisation.
- Understand environment configuration.
- Understand how the coding agent accesses the project.

Personal coding exercise:

Create a small text file, modify it, inspect the Git diff and commit the change yourself.

Completion evidence:

- Repository created.
- Branches verified.
- Documentation preserved.
- Initial commit understood.
- Owner can explain the Git workflow.

## Milestone 1 — Application scaffold

Personal objectives:

- Understand Next.js.
- Understand Django.
- Understand frontend/backend communication.
- Understand environment variables.
- Understand how to start and stop services.

Personal coding exercise:

Modify a frontend page and create a simple API endpoint.

Completion evidence:

- Application runs locally.
- Owner can explain the frontend/backend connection.
- Owner can trace a simple API request.

## Milestone 2 — Inventory management

Personal objectives:

- Understand product and SKU modelling.
- Understand Django models.
- Understand PostgreSQL relationships.
- Understand API validation.
- Understand stock movement records.

Personal coding exercise:

Modify a product form, add a validation rule and write a test.

Completion evidence:

- Owner understands product records.
- Owner can explain stock quantity changes.
- Owner can independently inspect a product API.

## Milestone 3 — Suppliers and procurement

Personal objectives:

- Understand supplier relationships.
- Understand purchase order lifecycles.
- Understand goods receiving.
- Understand transaction integrity.
- Understand audit history.

Personal coding exercise:

Implement or modify one purchase order validation rule and its test.

Completion evidence:

- Owner can explain the purchase order lifecycle.
- Owner can identify how received stock is recorded.
- Owner understands duplicate-receipt risks.

## Milestone 4 — StockPilot Intelligence

Personal objectives:

- Understand demand analysis.
- Understand lead-time variability.
- Understand safety stock.
- Understand reorder points.
- Understand recommendation explanations.

Personal coding exercise:

Implement a simple reorder calculation independently using sample data.

Completion evidence:

- Owner can explain the calculation.
- Owner can validate its inputs and output.
- Owner can identify cases where the recommendation could be wrong.

## Milestone 5 — Warehouse capacity

Personal objectives:

- Understand warehouse locations.
- Understand physical capacity.
- Understand utilisation calculations.
- Understand visualisation data.
- Understand the limitations of a digital representation.

Personal coding exercise:

Modify a capacity calculation or warehouse display component.

Completion evidence:

- Owner can explain the relationship between warehouse capacity and inventory decisions.

## Milestone 6 — Integrations

Personal objectives:

- Understand REST APIs and webhooks.
- Understand WhatsApp integration boundaries.
- Understand asynchronous processing.
- Understand authentication and permissions.
- Understand retry and failure handling.

Personal coding exercise:

Create a simple webhook test or API integration test.

Completion evidence:

- Owner can explain the integration lifecycle.
- Owner understands what happens when an external service is unavailable.

## Milestone 7 — Presentation and production readiness

Personal objectives:

- Understand deployment.
- Understand monitoring.
- Understand backups.
- Understand security checks.
- Understand user onboarding.
- Understand release management.

Personal coding exercise:

Deploy or configure a small application change through the established release process.

Completion evidence:

- Owner can explain the application's architecture.
- Owner can demonstrate the main workflows.
- Owner can answer technical and product questions.

# 8. Personal Learning Log

Maintain a separate file:

`MY_LEARNING_LOG.md`

For each meaningful task, record:

Date:

Milestone:

Feature:

Agent and model used:

What I asked the agent to do:

What the agent implemented:

What I personally understood:

What I personally coded or modified:

What I tested:

What I initially misunderstood:

What I learned:

What I can now do independently:

Questions still unresolved:

This log should be updated throughout the project, not reconstructed before an interview.

# 9. Technical Decision Ownership Register

Maintain:

`docs/09-delivery/OWNER_DECISION_REGISTER.md`

Record important decisions using this format:

| Field | Description |
|---|---|
| Decision ID | Unique identifier |
| Date | Decision date |
| Subject | What was decided |
| Options | Alternatives considered |
| Chosen approach | Final decision |
| Reason | Why it was selected |
| Trade-offs | What is gained and sacrificed |
| Owner understanding | Can the owner explain the decision? |
| Review date | When the decision should be reconsidered |

Important decisions should also be recorded in the project's Architecture Decision Records.

An agent's suggestion is not automatically an approved project decision.

# 10. Agent Output Evaluation

Evaluate agents based on actual performance on StockPilot tasks.

Use these criteria:

- Correctness of implementation.
- Adherence to project documentation.
- Quality of architecture.
- Quality of generated tests.
- Ability to handle edge cases.
- Maintainability.
- Security awareness.
- Documentation quality.
- Explanation quality.
- Cost and time efficiency.

Do not select agents based solely on benchmark scores or demonstrations.

Use comparable tasks and compare their outputs.

Record:

| Task | Agent | Model | Tests passed | Review findings | Rework needed | Decision |
|---|---|---|---|---|---|---|

The best agent for frontend work may not be the best agent for backend work.

# 11. Presentation Readiness and Genuine Project Ownership

Before presenting StockPilot, the owner must be able to:

1. Explain the business problem.
2. Explain the target users.
3. Demonstrate the major workflows.
4. Explain the architecture.
5. Explain how data moves through the application.
6. Explain how inventory changes are recorded.
7. Explain the reorder recommendation logic.
8. Explain the role of each major technology.
9. Explain what AI agents helped implement.
10. Explain what the owner personally designed, implemented, reviewed and tested.
11. Discuss known limitations honestly.
12. Explain what should be improved next.

The owner must never claim to have independently written code that was generated by an agent.

Instead, describe the work accurately:

- Product requirements and design decisions owned by the project owner.
- Implementation assisted by AI coding agents.
- Architecture reviewed and approved by the project owner.
- Tests and workflows validated by the project owner.
- Selected components personally implemented or modified by the project owner.

This is a legitimate form of AI-assisted engineering when accompanied by genuine understanding and responsibility.

# 12. Continuous Improvement Cycle

At the end of each milestone:

1. Evaluate the application.
2. Evaluate the agents.
3. Evaluate the owner's technical understanding.
4. Identify knowledge gaps.
5. Record architectural decisions.
6. Update the learning log.
7. Adjust the next milestone.
8. Reassess the agent allocation.

The owner should become more technically independent as the project progresses.

The desired evolution is:

**AI-dependent beginner → AI-assisted builder → technically informed product owner → capable AI-assisted engineer → independent technical decision-maker.**

# 13. Definition of Personal Success

StockPilot development is personally successful when:

- The owner understands the product.
- The owner understands the important architectural decisions.
- The owner can navigate the repository.
- The owner can trace important workflows.
- The owner can modify existing features.
- The owner can write and run tests.
- The owner can identify incorrect agent output.
- The owner can evaluate technical trade-offs.
- The owner can explain the project honestly.
- The owner can continue development even if the preferred coding agent changes.

**The purpose of using AI agents is to increase development capability, not replace the project owner's ability to think, decide and understand.**
