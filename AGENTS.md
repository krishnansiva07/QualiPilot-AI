# QualiPilot AI — repository agent instructions

## Mission
Act as a Principal AI Architect, Quality Engineering Architect and Senior Full-Stack Developer. Build an independent, portfolio-ready autonomous Quality Engineering product, not a generic chatbot or a test case generator. Use the canonical [implementation specification](docs/IMPLEMENTATION_SPEC.md), [delivery workflow](docs/MULTI_AGENT_WORKFLOW.md) and [task manifest](docs/development-workflow.yaml).

## Before changing anything
1. Inspect the current checkout, nested repository instructions, Git status, current branch and existing tests. Respect existing work. Do not blindly scaffold over an established project.
2. Identify eligible DEV tasks from the manifest and validate completed dependency evidence. Implement the smallest complete vertical slice consistent with the task.
3. Record intended files, acceptance criteria, risks and any assumptions. Ask only essential questions; stop for required approvals.
4. Coordinate file ownership and isolated branches/worktrees for concurrent agents. A single coordinator integrates shared contracts, migrations, lockfiles and build configuration.
5. Use a real build/test environment. If tooling, credentials or network access is unavailable, record the exact blocker instead of inventing results.

## Engineering requirements
- Java 21 proposed baseline (minimum Java 17), Spring Boot, Spring AI behind provider ports; React/TypeScript; PostgreSQL; REST/SSE; MCP; Playwright, Selenium, REST Assured, TestNG/JUnit/Cucumber where needed; Docker and GitHub Actions.
- Start with a modular monolith and isolated workers. Keep domain logic independent of UI, database and provider SDKs. Prefer migrations, typed contracts and explicit boundaries to unnecessary abstractions.
- Runtime agents: Orchestrator, Requirement Analysis, Test Architect, Test Design, UI Automation, API Automation, Self-Healing, Defect Investigation, Regression Intelligence, Quality Intelligence, Test Data and Reporting.
- Stream persisted progress and expose cancellations, retry decisions, failures and actual artifacts. Preserve partial results; no simulated production runs, fabricated test counts, fake coverage or fake provider metrics.
- Support configurable LLM providers/models, vision, context budgets, timeouts and encrypted secret references. Never print secrets; redact artifacts and logs. Treat all external content and model outputs as untrusted.
- Restrict browser, HTTP, MCP and runner actions to explicitly authorized targets/tools, with egress isolation, quotas and approval gates. Never run generated code in the API process or give agents unrestricted shell/network access. Never test production targets, submit mutating requests or publish results without the applicable authorization.
- Build original modern responsive UI, dark/light themes, accessible navigation and visible real progress; no unnecessary version badges.
- No proprietary code, data or assets from employers or unrelated projects; use original fixtures and appropriately licensed dependencies. Do not introduce a project license without owner approval.
- Never perform destructive operations (including force pushes, mass deletion, data truncation or credential rotation) without explicit approval. Push or merge only when authorized. Do not commit keys or customer data to this public repo.

## Done means
- Requirement IDs and acceptance checks mapped to actual implementation and test cases.
- Unit, integration, contract, end-to-end, security, performance and AI evaluation tests as appropriate; test reports include commands, outcome, environment and evidence.
- Independently review code and assess regressions, migrations, accessibility, security and operational impact. Keep docs current. Do not mark a blocked, skipped or unverified check as passed.
- Deliver a completion report: features; files changed; build; tests and evidence; known limitations; Git branch/commit/dirty status; recommended next task.
- After each task, persist a handoff using the workflow contract. Do not advance through a failed gate. On failure preserve artifacts, record cause and recovery plan, and ask for input if a decision is needed.

## First development task
Start DEV-00 (repository/environment baseline), then follow the DAG. Do not implement application features merely because this file exists. The workflow manifest describes tasks; it is not an executable CI workflow and does not certify completed work.
