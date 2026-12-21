# QualiPilot AI — Master implementation specification

**Baseline:** 22 December 2026 IST · **State:** Proposed development contract; no product code implemented at authoring time  
**Repository:** https://github.com/krishnansiva07/QualiPilot-AI · **Default branch:** main  
**Owner:** Repository owner / product sponsor. Changes to scope, licensing, destructive actions, production access and publication need owner approval.

## 1. Product definition

### Vision
An autonomous, evidence-driven Quality Engineering platform that understands authorized software applications, converts requirements and observations into risk-based tests, creates and runs automation, diagnoses failures and evaluates release readiness. An LLM proposes and reasons; deterministic engines authorize, validate, execute and measure.

### Personas
| Persona | Goal |
|---|---|
| QA engineer | Discover a target, design cases, generate runnable tests, investigate failures |
| Automation architect | Reuse existing frameworks, review generated code and patterns, control execution |
| Quality lead | Observe coverage, release risk, defects, decisions and audit history |
| Platform administrator | Configure providers, permissions, infrastructure, quotas, integration scope |

### Primary journey
1. Create a project and authorized environment; configure a credential reference and LLM provider.
2. Submit a URL, requirement documents, OpenAPI file, repository snapshot or natural-language testing objective.
3. Orchestrator classifies intent, checks authorization and builds a typed task DAG with cost/time estimates.
4. User reviews scope when required; workflow discovers the application and normalizes observations.
5. Agents produce requirements, risk-based test strategy, traceable cases and synthetic test data.
6. Automation agents generate reviewable UI/API code against selected frameworks, then compile/validate it in isolation.
7. Execution engine performs real tests in an allowlisted environment. Capture results, logs, traces, screenshots and metrics.
8. Failure investigation classifies assertions, application, environment, data and infrastructure failures. Eligible locator healing is proposed and independently validated.
9. Reporting computes coverage and release readiness from actual evidence, identifies unresolved risk, and supports export.

### Scope and exclusions
MVP: one local demo app with reproducible UI and API flows, one OpenAI-compatible text provider, PostgreSQL, persistent jobs, browser discovery, generated and executed Playwright tests and API tests, traceability, SSE, basic responsive UI, report and Docker-based local setup. Other providers, Selenium/TestNG/Cucumber adapters, expanded MCP, advanced healing, enterprise integrations and scale arrive incrementally.
Not in MVP: arbitrary production browsing, autonomous security exploitation, unbounded internet crawling, executing unknown binaries on the host, destructive production data changes, autonomous defect publication, commercial licensing or guaranteed certification. Do not claim absent features are available.

## 2. Requirements and acceptance contract

Priority: P0 = MVP blocking; P1 = enterprise core; P2 = extension. Every listed requirement is planned, not completed.

| ID | Priority | Requirement / observable acceptance |
|---|---|---|
| F-01 | P0 | Create project/environment with explicit URL and scope; unauthorized host/redirect is denied; project assets isolated. |
| F-02 | P0 | Natural-language request yields structured objective, task DAG, estimated resource budget and explicit assumptions; incomplete authorization blocks execution. |
| F-03 | P0 | Configurable provider URL/model/secret ref/temperature/timeout/context and output token limits; usable connection diagnostic, no secret return. |
| F-04 | P1 | OpenAI, Azure OpenAI, Anthropic, Gemini, Groq, local and compatible providers share capability-aware adapter; each supported provider has contract tests and a documented live status. |
| F-05 | P0 | Upload supported requirements or OpenAPI docs with validation; extract source anchors, requirements and ambiguities, including unknowns. |
| F-06 | P0 | Discover an allowed URL using isolated browser; store page graph, DOM/accessible element observations, screenshot refs and source timestamps. |
| F-07 | P0 | Generate risk-based strategy and test cases with requirement links, preconditions, steps, oracle, expected outcomes and priority; validate schema and references. |
| F-08 | P0 | Generate Playwright UI code and API test code; compile/validate, retain original and reviewed revisions, export source; no silent execution. |
| F-09 | P0 | Execute UI and API tests against authorized demo environment; actual exit code and test results determine run status; evidence downloadable. |
| F-10 | P0 | Persistent task DAG, dynamic agent selection, bounded parallelism, progress, retries, timeouts, cancellation and restart recovery; prove with integration tests. |
| F-11 | P0 | Stream sequenced SSE events; reconnect replays available events without duplication; history reconstructs a run. |
| F-12 | P1 | MCP registry with tool schemas, capability scope, allowlist, human approval for side effects; discovery/browser/vision tool calls auditable. |
| F-13 | P1 | Vision analysis accepts approved sanitized screenshots, records confidence and evidence, reports unavailable/uncertain rather than guessing. |
| F-14 | P1 | Self-healing proposes alternative locator from evidence, independently validates semantic identity and behavior, requires approval before source change; unchanged oracle. |
| F-15 | P0 | Failure evidence links result, logs, assertion, screenshot/trace when applicable; classify probable cause with confidence and distinguish hypothesis from observed fact. |
| F-16 | P1 | Regression impact maps changed files/endpoints/requirements to tests and confidence; unmapped changes prompt conservative broader execution. |
| F-17 | P0 | Bidirectional requirement → case → script revision → result → evidence traceability; orphaned links flagged. |
| F-18 | P1 | Synthetic data with seed, constraints, validity and cleanup; no production personal data by default. |
| F-19 | P1 | Import existing automation framework through explicit workspace and adapter; detect conventions; changes reviewable; no overwrite without approval. |
| F-20 | P1 | GitHub/CI integration with scoped credentials, triggered run, evidence export, optional status publication approval; secrets never enter prompts. |
| F-21 | P0 | Dashboard and release report calculate pass/fail/blocked/skipped/not-run separately, coverage by known requirement universe, risks, evidence and missing-data warnings. |
| F-22 | P0 | Responsive light/dark UI: Dashboard, Workspace, Agent Monitor, Test Repository, Automation Studio, Execution Centre, Defect Intelligence, Reports and Settings; staged capabilities truthful. |
| F-23 | P0 | Role-checked API and downloads, audit approvals, redaction, target and artifact access controls; tests deny cross-project object access. |
| F-24 | P1 | Selenium, REST Assured, TestNG, JUnit and Cucumber integrations selected via framework adapter and documented compile/run contracts. REST Assured is the preferred Java API adapter. |
| F-25 | P0 | Artifact integrity, manifests, cleanup and safe download; missing artifact is explicit error; large artifacts saved incrementally without silent truncation. |
| F-26 | P1 | Persistent regression baselines, visual comparison thresholds/masking and review; separate deterministic diff from model interpretation. |
| F-27 | P1 | Reports export JSON/HTML and optional PDF/JUnit XML with run ID, provenance, outcomes and evidence links; no sensitive content by default. |
| F-28 | P1 | Model evaluations on original fixtures measure valid output, correctness, traceability, hallucinated evidence, healing precision and cost. |

## 3. Architecture and technology decisions

### Baseline decisions
- Java 21 LTS proposed for a new repository, with Java 17 as minimum if dependency/environment constraints require it; pin compatible supported versions during DEV-01. Maven wrapper. Spring Boot and Spring AI behind own LLM interfaces.
- React + TypeScript + accessible component primitives, Vite, strict TS and a shared typed API client; Tailwind CSS acceptable, not mandatory.
- PostgreSQL with Flyway migration history. Local filesystem artifact adapter outside web root; later S3-compatible adapter. PostgreSQL durable queue/state initially, no mandatory Redis/Kafka/vector database.
- Modular monolith backend with strongly bounded packages; separately deployed worker process/container for generated code and browser work. Avoid distributed microservices until measured need.
- OpenAPI REST contracts; SSE for unidirectional progress. MCP clients behind a policy broker rather than direct browser/frontend credentials.
- Browser tooling: Playwright TypeScript first, isolated browser context per run. Java REST Assured runner preferred for API; optional Playwright API for first slice if justified in ADR. Selenium and test framework adapters later.
- Development and local acceptance via Docker Compose; CI uses pinned toolchain and deterministic fixtures. Real LLM tests opt-in, never required for uncredentialed CI.

```mermaid
flowchart TD
  UI[React workspace and dashboards] --> API[Spring Boot REST and SSE]
  API --> POL[Auth and authorization policy]
  POL --> ORCH[Orchestrator and durable scheduler]
  ORCH --> AG[Typed runtime agents]
  AG --> LLM[LLM provider gateway]
  AG --> BROKER[Tool and execution policy broker]
  BROKER --> MCP[MCP allowlisted tools]
  BROKER --> W[Isolated runner and browser workers]
  API --> DB[(PostgreSQL state and event log)]
  ORCH --> DB
  W --> ART[(Artifact storage)]
  W --> DB
  MCP --> TARGET[Authorized target]
  W --> TARGET
```

### Proposed repository layout
Adapt to actual checked-out tree and conventions; new development code is not yet present.

```text
backend/             Maven reactor or single module with internal modular boundaries
  src/main/java/.../qualipilot/
    project/ identity/ policy/ orchestration/ agent/ llm/ tool/
    discovery/ requirement/ testcase/ automation/ execution/
    artifact/ defect/ regression/ quality/ reporting/
  src/main/resources/db/migration/
  src/test/
frontend/            React features, shared design system, typed API client
workers/
  playwright/        Browser discovery and UI execution
  java-runner/       REST Assured / Selenium framework adapters
contracts/           OpenAPI, versioned JSON schemas and event contracts
fixtures/            Original demo UI/API, docs and deterministic evaluation datasets
infra/               Docker Compose, runner isolation, health probes, scripts
docs/                Spec, ADRs, delivery workflow, user/developer guides
.github/workflows/   Build, test, security scan (created during development)
```

Each module exposes application-service interfaces; controllers call use cases rather than repositories directly. Infrastructure implements ports. No cross-module database writes except via defined interfaces. Shared contracts owned by coordinator; validate backward compatibility.

## 4. Runtime agent system

These agents are product capabilities, not development agents. The orchestrator selects only required nodes; deterministic validation and worker execution are not delegated to an LLM.

| Agent | Inputs | Outputs | Controls |
|---|---|---|---|
| Orchestrator | Objective, project policy, provider capabilities, budget | Plan DAG, approvals, statuses, final summary | Policy checks, bounded fan-out, durable state |
| Requirement Analysis | Documents, target observations, objective | Requirements, source anchors, ambiguities | Cite source, separate inferred/explicit |
| Test Architect | Requirements, discovery graph, constraints | Strategy, risk matrix, coverage goals | Validate scope and risk rationale |
| Test Design | Strategy, requirement IDs, data constraints | Structured cases and oracle | Schema, traceability and dedup validation |
| UI Automation | Cases, locator evidence, framework | Script revisions, compile results | Isolated sandbox, no hidden behavior |
| API Automation | API spec/cases, allowed methods, auth refs | API test scripts, schemas | Mutations opt-in, auth handled outside prompts |
| Self-Healing | Failed locator, previous/new evidence, test oracle | Ranked repair proposal, validation evidence | No assertion weakening; approval to persist |
| Defect Investigation | Actual run evidence and logs | Hypotheses, reproducibility, probable category | Confidence, distinguish observation from inference |
| Regression Intelligence | Diff, dependency map, prior cases/runs | Selected tests, impact reasons, uncertainty | Conservative fallback on unknown mapping |
| Quality Intelligence | Requirements, cases, results, risks | Coverage and release decision inputs | Deterministic formulas; missing data explicit |
| Test Data | Constraints, synthetic seed, target policy | Dataset, provenance, setup/cleanup plan | No real personal data; cleanup scope |
| Reporting | Verified artifacts and quality findings | Summary, traceability, report export | Evidence integrity and redaction |

### Agent contracts
AgentDefinition: id, purpose, supported input/output schema, required tools, permissions, model capability requirements, budget and timeout.
Task: taskId, runId, agentId, objective, dependency IDs, policy snapshot ID, input artifact refs, attempt, idempotency key, deadline, token limit and tool limit.
AgentResult: taskId, status, output refs, evidence refs, confidence (if applicable), warnings, usage (actual or UNKNOWN), validation errors and next-action suggestions.
ToolCall: run/task ID, capability, approved scope, sanitized arguments, idempotency key, deadline. ToolResult: real status, timestamps, evidence refs, sanitized error and retryability.
Validate schema and authorization on every boundary; never interpret natural-language output as tool permission. Persist prompt template identifier and model configuration, redact stored prompt/response; do not retain chain-of-thought.

### Runtime DAG examples
Full suite: intake/authorization → plan → approval if needed → parallel [document analysis, browser discovery, API spec analysis] → strategy → cases → [test data, UI generation, API generation] → validation → execution authorization → bounded parallel workers → failure investigation + optional healing proposal/recheck → quality computation → report.
Test design only: intake → requirements → strategy → cases → report; never invoke runners.
Failure-only: existing run → evidence integrity check → defect investigation → optional repair proposal → report.
Regression: validate diff → impact analysis → selected generation/execution → assessment. Unknown dependency coverage expands scope or asks user.
Planner may propose refinements, but cannot change authorization; planner output must be a finite acyclic graph with permitted dependencies and resource bounds.

### State and recovery
Run states: CREATED → PLANNING → AWAITING_APPROVAL (conditional) → QUEUED → RUNNING → SUCCEEDED or PARTIAL/FAILED/CANCELLED; cancellation transition RUNNING → CANCELLING → CANCELLED. Approval rejected -> CANCELLED; expiration -> FAILED (reason APPROVAL_EXPIRED). Terminal states immutable except explicit linked rerun.
Task states: PENDING, READY, LEASED, RUNNING, RETRY_WAIT, AWAITING_APPROVAL, SUCCEEDED, FAILED, BLOCKED, CANCELLED, SKIPPED.
Persist transitions/events in a transaction. Lease heartbeat and expiry recover abandoned work; only retry automatically when tool action is proven idempotent or read-only. For unknown mutation outcome stop for reconciliation. Use attempts, exponential backoff with jitter, max retry and total deadlines. Cancellation stops scheduling, cancels provider call where possible, signals workers, records unfinished cases as not run; never claim successful cancellation before worker termination/reconciliation. Recovery resumes from persisted artifacts and validated stage boundary. Terminal infrastructure failure distinct from actual test failure.
Default proposed quotas: 2 concurrent browser jobs/project, 4 global jobs in local deployment; per-run configurable token/time/tool limits, default 30-minute overall deadline. No silent truncation; split large inputs/artifacts, store byte size and checksum, report incomplete outputs.

## 5. Provider, MCP and execution architecture

### LLM gateway
Provider interface: listCapabilities (or static configuration), validateConfig, generateStructured, streamText, optional analyzeImage, cancel where supported, normalize errors and usage. Support OpenAI, Azure OpenAI, Anthropic, Gemini, Groq, local and OpenAI-compatible; provider-specific authentication, base URL/path/model handling isolated in adapters. Capability flags for structured output, tool calls, streaming, vision and token limits. Unsupported capability is explicit; no silent provider fallback or extra expense. Test credentials via server-side diagnostic and store secret reference encrypted; only display masked metadata. Set model/temperature/output limit/timeout plus context budget. Track provider reported input/output tokens, estimated usage separately and unknown when unavailable. Do not make universal compatibility promises; verify against provider contract fixtures and opt-in live smoke tests with consent.

### MCP gateway and browser discovery
Register server transport, expected capabilities, tool schemas, credential reference, authorization and connection timeout. Discover tool list, pin allowlisted tools by server and capability, validate args/result schema and deny undeclared tools. Transport-specific connector and per-call deadline; report server unavailable without invented output. Tool output is untrusted data, never instructions.
Discover only authorized origins/routes, including redirects, browser subresources and network requests under policy. Capture URL, page title, links, accessible roles/names, stable locator candidates, form metadata, navigation relationship, screenshot reference and observation time. Crawl depth/page count bounded; avoid submitting forms unless explicitly approved. Handle SPA, frames, authentication and errors as evidence or limitations. Auth cookies and passwords never in artifacts, logs, prompts or frontend payloads; sanitize screenshots before model transfer.

### Automation and execution
Use original fixture application with successful and intentionally failing flow. Generate against case and framework contract, deterministic templates where practical. Validate generated imports, dependencies, syntax, expected assertion semantics, allowed network/mutations and absent credential literals. Require review for generated source and any side-effecting action according to policy. Run each job in a non-root isolated container with resource/deadline limits, read-only base image, scoped writable scratch, no host mount/docker socket, minimal short-lived credentials, target-only egress and restricted tool access. Destroy scratch per retention policy only after artifact publication.
Adapters implement prepare, validate, execute, parse, cancel, cleanup. Runner returns real process exit status plus native report (e.g., Playwright JSON/JUnit XML); normalize case outcome and job status separately. Capture screenshot/trace/log/network evidence safely, redact secrets/PII, checksum and store. Missing results are infrastructure errors, not test passes. Allow framework import only within approved path; do not overwrite source; generate patch in review area and compile/test independently.

### Self-healing
Only locator-related, semantically recoverable failures are eligible. Do not suppress assertions, change expected outcomes, bypass auth, disable checks or hide failures. Compare prior/new DOM role, accessible name, nearby context and unique match; exclude ambiguous targets. Candidate must be independently validated in isolated rerun against same oracle. Record original failure, candidate, confidence, validation, false-positive risk and approval. Mark healed executions separately from original runs; persist change only after approval. Track accepted correct heals and rejected/incorrect candidates.

## 6. Data model (logical)

| Entity | Essential fields/relationships |
|---|---|
| User, Role, ProjectMember | identity, project role, policy bindings |
| Project, Environment, TargetPolicy | owner, allowlisted hosts/ports/paths/methods, credential refs and approval snapshot |
| ProviderConfig, SecretReference | provider/capabilities/model/budgets, encrypted reference, owner; no API key on read contracts |
| Document, Requirement | immutable revisions, source anchors, explicit/inferred flag, risk |
| DiscoverySnapshot, PageObservation | page graph, element descriptors, evidence refs |
| TestStrategy, TestCase, CaseRevision | requirements, risk, preconditions, steps, oracle, data refs, status |
| Script, ScriptRevision, Framework | case revision refs, language/path/hash, review and validation status |
| Run, Plan, Task, Attempt | project, policy snapshot, DAG, states, lease, deadlines, parent run, idempotency keys |
| Execution, TestResult | case and script revision, runner, real outcome, timing and evidence refs |
| RunEvent, Approval | monotonically increasing run sequence, sanitized payload; actor, scope hash, expiry and decision |
| Artifact | owner/project/run, MIME, byte count, checksum, URI, classification, retention and publication status |
| DefectFinding, HealingProposal | failure evidence, category, hypothesis/confidence, changed locator, verification and decision |
| RegressionImpact, ReleaseAssessment | baseline/diff links, risk inputs, metric definitions, result and explicit unknowns |
| Dataset, AuditEvent, UsageRecord | seed/provenance, actor/action/target, provider usage or unknown |

All tenant/project-owned records include project ID, timestamps, stable identifiers and authorization-filtered queries. Foreign keys and unique indexes enforce traceability/idempotency. Revision records immutable; deletion follows retention/approved operation. Events and state update atomically; use outbox or transactionally written events and idempotent dispatch. Persist artifact publication status only after checksum verification. Migrations tested against clean and existing database.

## 7. API and event contracts (proposed)

Root: /api/v1 (internal API version is not a UI badge). JSON errors use stable code, safe message, correlation ID, optional field errors; no stack traces. IDs opaque. Cursor pagination, resource authorization, bounded uploads. Creation requests optionally accept idempotency keys; edits use optimistic concurrency.

| Method & route | Purpose |
|---|---|
| GET/POST /projects; GET/PATCH /projects/{id} | Project management |
| GET/POST /projects/{id}/environments | Target policy |
| GET/POST /providers; POST /providers/{id}/validate | Provider settings and diagnostic |
| POST /projects/{id}/documents; GET /documents/{id} | Validated upload/read |
| POST /projects/{id}/runs | Submit objective, scope, mode and budgets; return run ID |
| GET /runs/{id}; GET /runs/{id}/tasks | Plan, state, actual progress |
| GET /runs/{id}/events | SSE with Last-Event-ID replay, heartbeat |
| POST /runs/{id}/approvals/{approvalId}/decision | Idempotent scoped approve/reject |
| POST /runs/{id}/cancel; POST /runs/{id}/reruns | Cancel, explicit linked rerun |
| GET /projects/{id}/requirements; GET /projects/{id}/cases | Paginated traceable inventory |
| GET/PATCH /cases/{id}; GET /cases/{id}/revisions | Editable metadata / revision history |
| GET /scripts/{id}/revisions; POST /scripts/{id}/revisions/{rev}/review | Review scripts |
| GET /runs/{id}/results; GET /runs/{id}/findings | Actual normalized outcomes and findings |
| GET /artifacts/{id}; GET /artifacts/{id}/download | Authorized metadata/download |
| GET /projects/{id}/quality; GET /runs/{id}/report | Metrics and assessment |
| GET/POST /tools; POST /tools/{id}/validate | MCP configuration, scope and capability diagnostic |

Event envelope: runId, sequence, eventId, occurredAt (UTC), type, taskId?, attempt?, status?, summary, artifactRefs[], correlationId. Event types: run.created, plan.ready, approval.requested/decided, task.started/progress/retry/succeeded/failed/blocked, artifact.published, test.result, usage.recorded, run.cancelling/finished. SSE ID equals sequence in a run; deduplicate on reconnect; expired cursor triggers explicit snapshot reload. Progress is completed eligible tasks/known planned tasks, not invented token-based percentages. Authorization applies to SSE and artifact streams as well as REST. OpenAPI and schemas finalized prior to frontend parallel work.

## 8. UX specification

Original modern responsive UI, sidebar navigation desktop; mobile collapsible navigation. Dark/light accessible themes, keyboard navigation, screen reader labels, focus indicators, responsive tables and virtualized logs/artifacts. Use meaningful status text, not color alone. Do not show product version numbers as decorative content.
| Screen | Required actions and states |
|---|---|
| Quality Dashboard | Project/environment filters, actual KPIs, risk/coverage, recent runs, empty/loading/error states |
| AI Testing Workspace | Objective, targets, files, scope, plan outline, approve/reject, progress, cancel, outputs and follow-ups |
| Agent Monitor | DAG and dependency status, task attempt/elapsed, streaming sanitized logs, tool calls, token usage (unknown explicit) |
| Test Repository | Search/filter cases/requirements, traceability matrix, revisions, edit/import/export and review |
| Automation Studio | Framework selection, generated source and diffs, validation evidence, approval/run/export |
| Execution Centre | Jobs/results, case drilldown, screenshots/trace, history, permissions, cancellation/rerun |
| Defect Intelligence | Classifications and hypotheses, evidence, healing proposals and approval/audit |
| Reports | Coverage, risk, release recommendation with gates, export and missing evidence warnings |
| Settings | Providers/capabilities/secrets masked, project policies, MCP configuration, roles and quotas |

Screens may be staged; hide unavailable actions or identify as planned, never fake results. Separate generated output, actual evidence, suggested action and confirmed action. Long logs load in chunks, allow download; preserve state on refresh.

## 9. Security and operational requirements

| ID | Requirement and verification |
|---|---|
| N-01 | Project-scoped roles (admin/maintainer/tester/viewer), deny-by-default and object-level authorization; tests for cross-project access, downloads/SSE/approvals. |
| N-02 | Target allowlist and SSRF protection for target URLs, provider URLs and MCP; validate URL, DNS/address at connect time, redirects, scheme and IP rules; deny metadata, internal and loopback except explicitly configured isolated demo policy; enforce worker network independently. |
| N-03 | Store secrets in environment/vault/encrypted references, use least privilege, separate local and release configs. Redact logs and screenshots; do not send credentials/PII in model context or commit files. |
| N-04 | Untrusted uploaded docs, AI output and page/tool text are data. Prompt injection tests, typed schema, policy authorization outside LLM; allowlisted tools; no direct shell. |
| N-05 | Runner sandbox: process isolation, non-root, no privileged mode/host secrets/socket; resource/time limits, approved image/dependency policy, scoped egress; test containment and cleanup. |
| N-06 | Approval for side effects: writes, mutating API/auth actions, generated source changes, external publication, destructive ops; include exact scope, actor, expiry/hash and reapproval on scope change. Reject replay and privilege escalation. |
| N-07 | Input/upload limits and content type verification, filename/path traversal defense, archives expanded with quotas; artifact ACLs, integrity and retention; sanitize report HTML. |
| N-08 | Secure session/auth strategy and CSRF/CORS as applicable, TLS for deployed environments, no open defaults, explicit local-only demo setup. |
| N-09 | Rate limits, bounded concurrency/queues, provider budgets, retry/circuit breaker, health/readiness, timeouts and structured sanitized telemetry. |
| N-10 | Security scanning (dependencies, secrets, static checks, container images); pinned dependencies/lockfiles, SBOM for release. Review licensing before adoption. |
| N-11 | Database backups and restore drill; forward migrations and recovery plan; no destructive rollback without approval. Document retention and recovery targets. |
| N-12 | Accessibility baseline keyboard/focus/contrast, responsive layout, test-supported status and localization-ready date formatting. |
| N-13 | Observability: correlation/run/task IDs, queue age, provider latency, token counts, retry frequency, actual durations, runner health and alerting thresholds. |
| N-14 | Explicitly record policy decision, model/provider and prompt template IDs, source revisions, approvals, tool calls and artifact integrity; audit data access-controlled. |

Approval is a real persisted scoped decision, not an LLM message. Safe read-only actions in a preapproved project policy may proceed without prompts. For the public repository use synthetic fixtures and no employer or customer content.

## 10. Quality intelligence and release gate

Metric definitions: requirement design coverage = distinct in-scope known requirements linked to approved cases / total known in-scope requirements. Execution coverage = distinct in-scope requirements with latest applicable executed results / same denominator. Report numerator, denominator, scope and unknown items; if denominator absent, unavailable. Case pass rate = passed/(passed+failed) for executed determinate cases; separately report errors/blocked/skipped/not-run and originally failed/healed cases. Flakiness = cases with contradictory outcomes on equivalent builds/environments across defined window / comparable repeated cases. Execution reliability = jobs completing with parseable evidence / started jobs; excludes declared cancellations with count disclosed. Agent structural accuracy = valid outputs / evaluated outputs; semantic correctness separately on reviewed labeled fixture. Healing precision = verified correct accepted heals / accepted heals; include eligible/attempted and false positives. Tokens by provider actual usage or unknown; estimate cost only when price config and usage known.
Release assessment rules (initial configurable proposal): BLOCKED for missing mandatory evidence, critical unresolved risk, unauthorized execution or failed mandatory smoke case; CONDITIONAL for documented noncritical risks requiring human acceptance; READY only when configured mandatory gates met and known data sufficient. Human owns release decision. Never infer all risks absent based on empty dataset.

## 11. Testing and non-functional acceptance

All targets below are **proposed acceptance budgets**, not attained measurements. Record machine, dataset, build, sample size and configuration; rebaseline only with documented approval.

- Unit: planner DAG/cycle/schema, metric calculations, provider normalization, URL policy, approval state, parsers; target >=80% line coverage for core policy/orchestration/domain, no coverage claim until measured.
- Integration: PostgreSQL Testcontainers/migrations, durable lease and restart, event replay, artifact integrity, provider/MCP mock contracts, authorization and cancellation. Test real browser worker against demo target.
- API/contract: schema compatibility, role boundaries, optimistic concurrency, malformed inputs, pagination, idempotency, stable errors.
- E2E: local fixture happy path, intentionally failing case, denied target, approval rejected, cancellation, restart/replay, report download, responsive UI/accessibility.
- AI evaluations: original reviewed prompts, expected structured outputs and adversarial injected content, deterministic schema and policy gates; repeat live-model tests separately from CI and label model/config. Initial goal >=95% structured validity on >=30 fixtures, zero fabricated evidence references and zero unauthorized tool executions in suite; report semantic scoring with rubric and sample size. No claim of general-world accuracy.
- Security: threat model, SSRF/redirect/DNS tests, prompt injection, cross-project access, malicious generated code, credential leak/redaction, path traversal, resource exhaustion, dependency scan.
- Performance/local scale baseline: 10 simultaneous clients, 2 worker jobs, 10,000 stored cases and 20,000 run events; propose p95 paginated read <=500ms and event visibility <=2s on stated dev machine excluding LLM delay; cancellation acknowledgment <=2s (worker exit separately measured). Test with load tool; document bottlenecks and real measurements.
- Reliability: kill worker mid-idempotent task, restart server, repeated delivery and lost connection; prove no duplicate side effect or fabricated status. Test partial results and artifact cleanup/recovery.

CI reports exact commands and passed/failed/skipped counts; do not turn integration failures into mock successes. Merge only if required gates pass or owner explicitly accepts non-security exception with documented residual risk. No exception for unauthorized access, credential exposure or fabricated evidence.

## 12. Delivery milestones and exit gates

| Milestone | Scope | Exit gate |
|---|---|---|
| M0 Foundation | Repository, architecture ADRs, skeleton, original demo, contracts, identity/policy, data/artifact state, UI shell, CI | Reproducible clean local boot, DB migration, fixture and CI checks; no secret exposure |
| M1 Runtime core | Provider gateway, orchestrator, durable scheduler, approvals, SSE, UI workspace | Actual provider integration opt-in, deterministic contract tests, recovery and SSE replay |
| M2 Test intelligence | Docs/API analysis, browser discovery, strategy/cases/traceability, synthetic data | Authorized discovery evidence and validated cases from fixture with source refs |
| M3 Executable MVP | UI/API generation, isolated execution, failure findings, quality/report and UI end-to-end | Actual happy/failure results on demo, permission/cancel/restart tests, complete report |
| M4 Agent intelligence | Healing, regression, vision, MCP and baseline visual comparison, agent evaluations | Healing precision/evidence, impact fallback, least privilege tools and measured evaluation |
| M5 Enterprise expansion | Provider matrix, frameworks/imports, CI/Git integrations, richer reports | Contract matrices, authorized integration smoke tests or explicit unsupported status |
| M6 Production readiness | Load, accessibility, security, resilience, operational docs and release candidate | Actual test/eval reports, threat review, restore drill, operating instructions, owner approval |

See development-workflow.yaml for task dependencies and MULTI_AGENT_WORKFLOW.md for agent handoffs. M0 starts on 23 December 2026; all dates after are not committed estimates. The development coordinator advances based on evidence, not time.

## 13. Decisions and open items
- Proposed Java 21/monolith/PostgreSQL queue/local artifact adapter and local demo target; confirm via ADR before implementation.
- Pick supported compatible tool versions during environment preflight; pin them in build files; no versions displayed in UI.
- Real LLM provider and endpoint/credentials supplied securely by owner; uncredentialed CI uses test doubles only, clearly labeled; no fabricated runtime results.
- Enterprise authentication/SSO, deployed infrastructure, provider pricing, retention, production targets, license and commercial distribution are owner decisions before those capabilities go live. Use explicit isolated local dev configuration first.
- No repository code existed at baseline inspection. Do not assume any subsequent clone remains empty; inspect again before implementation.
