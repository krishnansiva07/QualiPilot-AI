# Multi-agent development workflow

This document coordinates **development agents building QualiPilot AI**, not the twelve **runtime testing agents** inside the application. Read IMPLEMENTATION_SPEC.md first. The companion development-workflow.yaml is the authoritative declarative task DAG. It must be interpreted by a human, coding agent coordinator or a future workflow runner; it is not a standalone executable or GitHub Actions workflow.

## 1. Development roles

| ID | Development agent | Ownership and deliverables |
|---|---|---|
| D-00 | Delivery Coordinator | Baseline, dependency scheduling, scope/ownership arbitration, evidence ledger, integration, sponsor approvals and final reporting |
| D-01 | Principal Architect | ADRs, module boundaries, contracts, data model, dependency/toolchain decisions |
| D-02 | Backend & Data Engineer | API, domain, migrations, identity, authorization, artifacts, repositories |
| D-03 | AI & Orchestration Engineer | Provider adapters, runtime agent registry, planner, scheduler, jobs, evaluations |
| D-04 | Browser & MCP Engineer | Browser discovery, vision, tool broker and MCP contracts |
| D-05 | Automation & Execution Engineer | Code generation, framework adapters, isolated runner, native evidence parsing |
| D-06 | Frontend Engineer | React design system, typed client, all product screens, accessibility |
| D-07 | Quality & Security Engineer | Independent test/contract/evaluation/security review; threat model and gate decisions |
| D-08 | Platform & DevOps Engineer | Repeatable setup, Docker, CI/CD, observability, performance and restore |
| D-09 | Quality Intelligence Engineer | Requirement/case intelligence, defect/healing/regression logic, metric and report contracts |

A single coding agent may sequentially play multiple roles when true agent execution is unavailable. Never describe sequential work as parallel. Independent review should be performed by another agent or human when available; otherwise record review limitation and do not claim independent approval. Coordinator owns shared files and merges; agents may propose changes but must not concurrently edit a shared contract, migration sequence, lockfile or CI file.

## 2. Execution model

```mermaid
flowchart TD
  A[DEV-00 inspect and authorize] --> B[DEV-01 architecture and contracts]
  B --> C[Foundation work streams]
  C --> D{M0 evidence gate}
  D -->|pass| E[Provider and orchestration]
  E --> F{M1 gate}
  F -->|pass| G[Discovery and test intelligence]
  G --> H{M2 gate}
  H -->|pass| I[Automation, runner, evidence, UI]
  I --> J{M3 executable MVP gate}
  J -->|pass| K[Advanced agents and enterprise integrations]
  K --> L{M4 and M5 gates}
  L -->|pass| M[Hardening and production review]
  M --> N{M6 release gate + owner approval}
  D -->|fail| R[Preserve evidence, repair/retest or block]
  F -->|fail| R
  H -->|fail| R
  J -->|fail| R
  L -->|fail| R
  N -->|fail| R
  R --> A1[Coordinator rechecks affected dependencies]
  A1 --> B1[Resume failed or affected task, do not blindly restart]
```

Schedule eligible tasks from the YAML DAG, not visual stage number alone. All dependencies must be VERIFIED, required approvals present and overlapping file scope clear. A milestone gate depends on all required tasks for that milestone; later work does not bypass its predecessor's gate. Default concurrency: up to 4 independent development tasks plus coordinator; lower if tools are limited. Each role may own multiple tasks but do not schedule that role twice concurrently unless actual separate workers and non-conflicting scopes are available.

### Coordinator loop
1. Load latest repository tree, these documents, current branch and known ledger. Validate unique IDs and acyclic dependencies. Reconcile stale progress with actual Git commits, test results and current contracts. No task is automatically done because its docs exist.
2. For ready tasks, produce an assignment with task ID, goal, exact allowed files/modules, dependency artifact revisions, requirement IDs, acceptance checks, test commands and prohibited actions. Send to the named agent. If no agent capability available, use sequential execution and disclose.
3. Assign each active implementation task an isolated feature branch/worktree or a coordinated exclusive scope. Record base SHA. Agents work against immutable contract revisions and do not push directly to main.
4. Agent inspects existing code, plans small complete change, implements, tests, records evidence, and hands off a commit/patch plus review notes. Missing tools/config -> BLOCKED, no simulated success.
5. Coordinator checks diffs, tests and evidence, assigns independent reviewer, resolves conflicts/contracts, merges authorized changes into integration branch in dependency order. On changed contract invalidate affected reviews and rerun dependent tests.
6. Run milestone gate on integrated code using clean environment where feasible. Required failures/unknowns block the gate. If tests fail, route to owning task with reproducible evidence. Recheck once fixed.
7. Persist task state and reports, then schedule next eligible work. Ask owner only when scope/credentials/approval/destructive operations or material architectural decisions require it. Do not stall silently; publish blocker and exact next step.
8. After milestone passes, report files/commits, build/test commands and results, known limitations, security notes, Git status and next eligible tasks. Merge/push only when owner authorizes; no release until explicit owner approval.

### Task states and recovery
PLANNED → READY → ASSIGNED → IN_PROGRESS → REVIEW → VERIFIED. Other states: BLOCKED (prereq/environment/approval), FAILED (failed check), CANCELLED; NEEDS_REVIEW after changed dependency. A task transitions to VERIFIED only after acceptance check evidence and required review. Do not copy product runtime run states. Gate and review results are immutable records linked to tested commit.

On transient tooling failure, retry up to 2 times after recording error; do not retry credential, authorization or destructive failure automatically. Capture current status, preserve patches, and return exact blocker. If a task is cancelled, stop agent, protect uncommitted work, record changed files and remaining steps. For stale/ambiguous state, inspect local and remote Git and rerun applicable checks. Revert authorized integration changes with a normal reviewed commit, never force push or delete unrelated work. Data migrations use documented recovery plan; do not drop data automatically.

## 3. Handoff contract

Future development ledger is stored outside application runtime, e.g. ignored local .qualipilot-dev/ledger.json and review artifacts; commit only sanitized documentation and approved source. If collaborating across machines, use a shared sanitized issue/PR or explicitly approved ledger, not uncommitted local files. A completed task references immutable commit and reproducible evidence. No secret contents.

```yaml
task_id: DEV-XX
status: REVIEW
owner: D-XX
base_commit: "<git SHA>"
result_commit: "<git SHA or null>"
requirements: ["F-XX"]
dependencies:
  - task_id: DEV-YY
    tested_commit: "<SHA>"
scope:
  changed_files: []
  new_contracts: []
  migrations: []
implementation_summary: ""
checks:
  - command: ""
    outcome: NOT_RUN # PASS / FAIL / SKIPPED / NOT_RUN
    evidence_ref: null
    test_counts: null
    environment: ""
security_review: ""
assumptions: []
known_limitations: []
blockers: []
rollback_plan: ""
reviewer: null
next_eligible_tasks: []
```

Requirements, changed paths, commands, outcomes and evidence are mandatory. Record actual test counts when the test runner provides them; otherwise null. A SKIPPED/NOT_RUN required check blocks VERIFIED. For optional live provider smoke tests, record unverified provider/feature capability precisely. A review note includes findings, disposition and reviewed SHA.

## 4. Integration and review policy

- Each task owns a small cohesive module. Shared interfaces, schemas, migrations and dependency changes reviewed by D-01 and integrated by D-00. Lock logical scope to avoid concurrent modifications. Prefer additive backwards-compatible contract work; flag migration impact.
- Agents use branches named `dev/DEV-XX-short-name`, but coordinator can adapt to existing branch conventions. Do not create branches or push until authorized. Use normal commits; open PRs when appropriate; never bypass protection or overwrite existing work.
- Tests should accompany code, not be deferred entirely to D-07. D-07 validates on integrated code, independently checks evidence and tests negative paths. Run required compile/build, unit, integration, contract, UI/browser, security, evaluation, load and operational checks per milestone.
- Required human approvals: deployment/release, commercial licensing, external publication, real production target/mutating operation, secrets/paid provider setup, high-impact architecture changes and destructive Git or database operations. Scoped local synthetic fixture tests may proceed.
- Preserve original independent design and licensed dependencies. Public GitHub repo must contain no employer artifacts, live credentials or confidential data.
- CI must not accidentally call paid models or external targets. Test doubles only in explicitly labeled test environments. Real live smoke requires configured credential reference, model budget, target approval and explicit opt-in.
- No placeholder success: missing implementations remain blocked/unsupported. Generated docs alone never establish feature completeness.

## 5. How to start the first development session

Clone main and open the repository in the coding agent. Give the following instruction:

> Use AGENTS.md and docs/IMPLEMENTATION_SPEC.md as the project contract. Act as D-00 Delivery Coordinator and interpret docs/development-workflow.yaml. Inspect the current repository and environment, validate the DAG, then execute DEV-00. Once DEV-00 and its required checks are verified, execute DEV-01 and follow the dependency graph for M0 using independent development agents where supported. Keep concurrency within the manifest limit; isolate file ownership and branches, persist handoffs, and require independent review and milestone evidence. Implement real features with actual builds/tests only. Never expose secrets or proprietary material. Ask only for essential decisions, credentials or required approvals. Stop on failed gates and report the exact blocker. Do not push code to main unless separately authorized. At the end of the session report milestone, task states, actual test evidence, Git state and the next eligible tasks.

Initial goal for 23 December 2026: repository/environment preflight, architectural ADRs/contracts, reproducible foundation and original local fixture, subject to actual progress. Do not assume all M0 tasks can be completed in a day. Choose tool versions and dependencies based on the actual development environment. Do not claim feature implementation today.

## 6. Completion report (every task/milestone)
- Task/milestone and status; scope and requirement IDs.
- Implemented features and exact changed file list.
- Build/test commands, outcome, count (if measured), test environment and artifact paths.
- Security, policy, accessibility, migration or operational review; actual issues and blockers.
- Review evidence and dependency impact.
- Git branch, base/result commit and push/merge state; dirty working tree status.
- Known limitations and decisions taken without explicit guidance.
- Next eligible tasks and required owner approvals.
