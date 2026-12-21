# QualiPilot AI

An independent, enterprise-oriented autonomous Quality Engineering platform. QualiPilot AI is designed to discover authorized applications, derive test strategies, create and execute automation, investigate defects, and assess release readiness using verifiable evidence.

**Status:** Planning baseline (22 December 2026 IST). This repository currently contains the implementation specification and delivery workflow, not a working application. Development begins with the foundation milestone.

## Documentation

- [Master implementation specification](docs/IMPLEMENTATION_SPEC.md) — product requirements, architecture, contracts, security, quality gates and delivery milestones.
- [Multi-agent delivery workflow](docs/MULTI_AGENT_WORKFLOW.md) — development agent roles, coordination, handoff and operational rules.
- [Workflow manifest](docs/development-workflow.yaml) — declarative task DAG with ownership, prerequisites, output and acceptance gates.
- [AGENTS.md](AGENTS.md) — mandatory instructions for humans and coding agents working in this repository.

## Start development

```bash
git clone https://github.com/krishnansiva07/QualiPilot-AI.git
cd QualiPilot-AI
git switch main
```

Read the four documents before making changes. The delivery coordinator starts at **DEV-00**, verifies the baseline, executes the dependency graph, and stops at any unapproved scope, destructive action or unresolved security concern. Begin milestone M0; do not generate the entire platform in a single uncontrolled change.

The first demonstrable vertical slice is: authorized local application discovery → test strategy and cases → actual UI/API automation → evidence and release-readiness report.

This is an original personal project. Do not import employer-specific code, credentials, data, screenshots, proprietary assets or unlicensed dependencies. Test only explicitly authorized targets. A license is intentionally not selected; obtain the repository owner's approval before introducing one or publishing distributable releases.
