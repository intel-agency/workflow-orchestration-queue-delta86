# Workflow Execution Plan: project-setup

**Repository:** `intel-agency/workflow-orchestration-queue-delta86`
**Branch:** `dynamic-workflow-project-setup`
**Date:** 2026-04-13

---

## 1. Overview

| Field | Value |
|---|---|
| **Workflow Name** | `project-setup` |
| **Workflow File** | `ai_instruction_modules/ai-workflow-assignments/dynamic-workflows/project-setup.md` (canonical: `nam20485/agent-instructions`) |
| **Project Name** | workflow-orchestration-queue (OS-APOW) |
| **Project Description** | A headless agentic orchestration platform that transforms GitHub Issues into autonomous AI worker execution. Built on a Sentinel/Ear/Worker architecture using Python, FastAPI, and Docker DevContainers. The system polls for work, dispatches AI agents inside isolated containers, and reports results back — enabling "Zero-Touch Construction" from specification to verified PR. |
| **Total Main Assignments** | 6 |
| **Total Event Assignments** | 3 (create-workflow-plan, validate-assignment-completion, report-progress) |
| **High-level Summary** | Initialize the repository structure, create an application plan from the existing plan docs, scaffold the Python project, generate AGENTS.md, debrief on the workflow execution, then merge the setup PR and close it out. This workflow transforms the seeded plan documents into a fully structured, buildable project repository. |

---

## 2. Project Context Summary

### 2.1 Key Facts from plan_docs

| Area | Details |
|---|---|
| **Project** | workflow-orchestration-queue — an autonomous polling orchestrator for AI agent task execution |
| **Architecture** | 4-pillar: Sentinel (Brain/poller), Ear (FastAPI webhook receiver), State (GitHub Issues as DB), Hands (Opencode Worker in DevContainer) |
| **Languages** | Python 3.12+ (primary), PowerShell/Bash (shell bridge scripts) |
| **Frameworks** | FastAPI, Uvicorn, Pydantic, httpx (async HTTP client) |
| **Package Manager** | uv (Rust-based, replaces pip/poetry) |
| **Containerization** | Docker, DevContainers, docker-compose |
| **State Management** | GitHub Issues + Labels ("Markdown as a Database") |
| **Key Patterns** | Assign-then-verify distributed locking, jittered exponential backoff, shell-bridge execution, heartbeat coroutine |
| **Phases** | Phase 0 (Seeding) → Phase 1 (Sentinel MVP) → Phase 2 (Ear/Webhooks) → Phase 3 (Deep Orchestration) |

### 2.2 Existing Reference Code in plan_docs

The `plan_docs/` directory contains scaffolded reference implementations that guide the actual implementation:

- `orchestrator_sentinel.py` — Sentinel Orchestrator with polling, claiming, heartbeat, shell-bridge dispatch, graceful shutdown
- `notifier_service.py` — FastAPI webhook receiver with HMAC validation, event triage, env var validation
- `src/models/work_item.py` — Unified WorkItem model, TaskType/WorkItemStatus enums, `scrub_secrets()` credential scrubber
- `src/queue/github_queue.py` — ITaskQueue ABC + GitHubQueue (connection pooling, claim_task, post_heartbeat)

### 2.3 Key Constraints

- **No global.json** — Python project, not .NET. `global.json` at repo root is from the template and should be removed or ignored.
- **Action SHA Pinning** — All GitHub Actions workflows created must pin actions to specific commit SHAs (not version tags).
- **3 env vars only** (per Simplification Report S-3): `GITHUB_TOKEN`, `GITHUB_ORG`, `GITHUB_REPO`
- **Simplified defaults** — Env reset hardcoded to "stop", single-repo polling only, stdout-only logging, no `raw_payload` field
- **Self-bootstrapping** — The system is designed to build its own Phase 2 and Phase 3 after Phase 1 is manually seeded.

### 2.4 Known Risks from Plan Review

- **Race conditions in task claiming** (I-2) — Mitigated by assign-then-verify pattern in reference code
- **No jittered backoff** (I-3) — Mitigated in reference code with exponential backoff + jitter
- **Per-call HTTP client** (I-4) — Mitigated in reference code with shared `httpx.AsyncClient`
- **No heartbeat** (I-6) — Mitigated in reference code with `_heartbeat_loop` coroutine
- **Long-running subagent delegations** — 15+ minute runs with zero output; heartbeat is critical

---

## 3. Assignment Execution Plan

### 3.1 Pre-Script Event: `create-workflow-plan`

| Field | Content |
|---|---|
| **Assignment** | `create-workflow-plan`: Create Workflow Execution Plan |
| **Goal** | Produce this document — a project-specific workflow execution plan that maps the dynamic workflow to the project context |
| **Key Acceptance Criteria** | Dynamic workflow fully read; every assignment traced and read; all plan_docs read; structured plan produced; plan approved by stakeholder; committed as `plan_docs/workflow-plan.md` |
| **Project-Specific Notes** | plan_docs/ contains both specification documents and reference implementation code. All must be read to understand the project. The implementation spec is the primary app spec. |
| **Prerequisites** | None (this is the first event) |
| **Dependencies** | None |
| **Risks / Challenges** | Large volume of plan_docs to read and synthesize (7 documents + 5 source files + 1 HTML) |
| **Events** | None (this IS an event) |
| **Status** | IN PROGRESS (this document) |

---

### 3.2 Assignment 1: `init-existing-repository`

| Field | Content |
|---|---|
| **Assignment** | `init-existing-repository`: Initialize Existing Repository |
| **Goal** | Set up the repository with branch protection, GitHub Project, labels, renamed files, and an open setup PR |
| **Key Acceptance Criteria** | (1) Branch `dynamic-workflow-project-setup` created; (2) Branch protection ruleset imported from `.github/protected-branches_ruleset.json`; (3) GitHub Project created with Board columns (Not Started, In Progress, In Review, Done); (4) Labels imported from `.github/.labels.json` via `scripts/import-labels.ps1`; (5) Workspace/devcontainer files renamed to match repo name; (6) PR created from branch to `main` |
| **Project-Specific Notes** | This is a template clone with existing `.github/` configs. The repo already has a `workflow-orchestration-queue-delta86.code-workspace` file and `.devcontainer/devcontainer.json`. The `global.json` file is a .NET artifact that doesn't apply to this Python project — it should be noted but not necessarily removed (it's from the template). The branch `dynamic-workflow-project-setup` should already exist from this workflow-plan commit. The assignment must check if the branch already exists and reuse it. |
| **Prerequisites** | GitHub CLI (`gh`) installed and authenticated; `administration: write` scope for branch protection ruleset import |
| **Dependencies** | None (first main assignment) |
| **Risks / Challenges** | Branch protection ruleset import requires `GH_ORCHESTRATION_AGENT_TOKEN` (PAT with `administration: write`) — if this token is not available, the step must be reported and not silently skipped. GitHub Project creation requires `project` scope. The branch may already exist from the pre-script event. |
| **Events** | **post-assignment-complete:** `validate-assignment-completion`, then `report-progress` |

---

### 3.3 Assignment 2: `create-app-plan`

| Field | Content |
|---|---|
| **Assignment** | `create-app-plan`: Create Application Plan |
| **Goal** | Analyze the plan docs and create a structured application plan issue with phases, milestones, and labels |
| **Key Acceptance Criteria** | (1) Application template analyzed; (2) Project structure documented; (3) Plan uses Appendix A template; (4) Detailed phase breakdown; (5) All components/dependencies planned; (6) Tech stack and design principles followed; (7) Mandatory requirements addressed (testing, docs, containerization); (8) All acceptance criteria addressed; (9) Risks and mitigations identified; (10) Plan documented in a GitHub Issue; (11) Milestones created and linked; (12) Issue added to GitHub Project; (13) Labels applied |
| **Project-Specific Notes** | The plan docs are unusually comprehensive — the Implementation Specification v1.2 serves as the primary app spec, with the Architecture Guide v3.2 and Development Plan v4.2 as supporting docs. The Simplification Report v1 captures design decisions that should be reflected in the plan. The application plan should reference the 3 phases (Phase 1 Sentinel, Phase 2 Ear, Phase 3 Deep Orchestration) with Phase 1 as the initial milestone. The plan should note that reference implementation code exists in `plan_docs/` to guide development. Tech stack: Python 3.12, FastAPI, Pydantic, httpx, uv, Docker, async/await. No .NET — `global.json` is irrelevant. |
| **Prerequisites** | `init-existing-repository` completed; labels and GitHub Project exist; `plan_docs/` available |
| **Dependencies** | Labels and Project from `init-existing-repository`; GitHub Issue creation requires auth |
| **Risks / Challenges** | The plan docs are very detailed with some duplication across documents. The agent must synthesize rather than copy. The assignment says to look for `plan_docs/ai-new-app-template.md` — this file doesn't exist; the Implementation Specification v1.2 is the equivalent. The `orchestration:plan-approved` label must NOT be applied by this assignment — it's applied by the `post-script-complete` event later. |
| **Events** | **pre-assignment-begin:** `gather-context`; **on-assignment-failure:** `recover-from-error`; **post-assignment-complete (assignment-level):** `report-progress`; **post-assignment-complete (workflow-level):** `validate-assignment-completion`, then `report-progress` |

---

### 3.4 Assignment 3: `create-project-structure`

| Field | Content |
|---|---|
| **Assignment** | `create-project-structure`: Create Project Structure |
| **Goal** | Scaffold the actual project files — Python package structure, Dockerfiles, CI/CD, documentation, and development environment |
| **Key Acceptance Criteria** | (1) Solution/project structure created per tech stack; (2) All required project files and directories established; (3) Config files created (version pinning, Docker, etc.); (4) Basic CI/CD pipeline structure established; (5) Documentation structure created; (6) Dev environment configured and validated; (7) Initial commit with complete scaffolding; (8) Stakeholder approval; (9) Repository summary created (`.ai-repository-summary.md`); (10) All GitHub Actions pinned to commit SHAs |
| **Project-Specific Notes** | The project structure should follow the Implementation Spec's defined layout: `src/` with `models/`, `queue/`, `notifier_service.py`, `orchestrator_sentinel.py`; `scripts/` for shell bridge; `tests/` for test suite; `pyproject.toml` for uv; `Dockerfile` and `docker-compose.yml`. The reference code in `plan_docs/src/` provides the exact target structure. Docker healthchecks must use Python stdlib (not curl). All `COPY src/` must precede editable installs in Dockerfile. CI/CD should use `uv` for dependency management. The `.ai-repository-summary.md` must be created per the `create-repository-summary` spec. |
| **Prerequisites** | `init-existing-repository` and `create-app-plan` completed; application plan issue available for reference |
| **Dependencies** | Application plan from `create-app-plan`; labels and project from `init-existing-repository` |
| **Risks / Challenges** | The assignment template uses generic terms for tech stacks — must adapt all steps for Python/uv (not .NET or Node). `global.json` references should be omitted. The `uv` package manager is less common; the agent must use `uv` commands correctly. Docker healthcheck issue (no curl in base image) must be handled. All GH Actions must use SHA pinning. |
| **Events** | **post-assignment-complete:** `validate-assignment-completion`, then `report-progress` |

---

### 3.5 Assignment 4: `create-agents-md-file`

| Field | Content |
|---|---|
| **Assignment** | `create-agents-md-file`: Create AGENTS.md File |
| **Goal** | Create a comprehensive `AGENTS.md` at the repository root providing AI coding agents with project context, build/test commands, conventions, and architecture notes |
| **Key Acceptance Criteria** | (1) `AGENTS.md` exists at repo root; (2) Contains project overview; (3) Contains verified setup/build/test commands; (4) Contains code style section; (5) Contains project structure section; (6) Contains testing instructions; (7) Contains PR/commit guidelines; (8) Standard Markdown; (9) Commands validated by running them; (10) Committed and pushed; (11) Stakeholder approved |
| **Project-Specific Notes** | The existing `AGENTS.md` at the repo root is from the template and targets the orchestration infrastructure (opencode, devcontainers, workflows). The new `AGENTS.md` should be updated/rewritten to reflect the actual Python project context — uv commands, pytest, Python conventions, the Sentinel/Ear/Worker architecture. The `.ai-repository-summary.md` from the previous assignment provides complementary context. The existing `AGENTS.md` contains repository map, coding conventions, and tool use instructions that are still relevant to the orchestration infrastructure; these should be preserved or merged carefully. |
| **Prerequisites** | `create-project-structure` completed; build/test commands exist and can be validated |
| **Dependencies** | Project structure and `.ai-repository-summary.md` from `create-project-structure` |
| **Risks / Challenges** | Must validate that all listed commands actually work — if the project structure was just created, some commands may fail (e.g., no tests yet). The existing template `AGENTS.md` has significant orchestration infrastructure content that should not be lost. |
| **Events** | **post-assignment-complete:** `validate-assignment-completion`, then `report-progress` |

---

### 3.6 Assignment 5: `debrief-and-document`

| Field | Content |
|---|---|
| **Assignment** | `debrief-and-document`: Debrief and Document Learnings |
| **Goal** | Produce a comprehensive debrief report capturing lessons learned, successes, gaps, and recommended improvements from the entire project-setup workflow |
| **Key Acceptance Criteria** | (1) Detailed report following the structured 12-section template; (2) Documented in .md format; (3) All sections complete; (4) All deviations documented; (5) Reviewed and approved by stakeholders; (6) Committed and pushed; (7) Execution trace saved |
| **Project-Specific Notes** | The debrief should capture how well the plan docs guided the project setup. Key areas to evaluate: quality of the reference implementation code as a guide, whether the Simplification Report decisions were respected, any gaps between the plan docs and the actual implementation requirements. The execution trace (`debrief-and-document/trace.md`) should capture all commands run across all assignments. |
| **Prerequisites** | All 4 preceding assignments completed |
| **Dependencies** | Outputs and evidence from all prior assignments |
| **Risks / Challenges** | Requires accurate recall of the entire workflow execution. The 12-section template is extensive — the agent must be thorough. Deviations from the plan must be explicitly documented (per Plan Adjustment Mandate). |
| **Events** | **post-assignment-complete:** `validate-assignment-completion`, then `report-progress` |

---

### 3.7 Assignment 6: `pr-approval-and-merge`

| Field | Content |
|---|---|
| **Assignment** | `pr-approval-and-merge`: PR Approval and Merge |
| **Goal** | Resolve all PR review comments, obtain approval, merge the setup PR, delete the source branch, and close related issues |
| **Key Acceptance Criteria** | (1) CI checks pass (with up to 3 remediation cycles); (2) Code review delegated to `code-reviewer` subagent; (3) All review comments resolved per `ai-pr-comment-protocol.md`; (4) GraphQL verification that all threads are resolved; (5) Stakeholder approval; (6) PR merged; (7) Source branch deleted; (8) Related issues closed |
| **Project-Specific Notes** | The `$pr_num` input comes from `#initiate-new-repository.init-existing-repository` — the PR opened during assignment 1. Per the workflow, this is an automated setup PR and self-approval by the orchestrator is acceptable (no human stakeholder approval required). However, the CI remediation loop (Phase 0.5) MUST still execute — if CI fails, attempt up to 3 fix cycles before escalating. On successful merge, delete the `dynamic-workflow-project-setup` branch and close any related setup issues. |
| **Prerequisites** | `debrief-and-document` completed; PR exists from assignment 1 |
| **Dependencies** | PR number from `init-existing-repository`; all code changes from assignments 1–5 |
| **Risks / Challenges** | CI may fail due to the newly scaffolded project structure — lint, build, or test commands may not all pass initially. The PR comment protocol requires reading `ai-pr-comment-protocol.md` before starting. Auto-reviewer bots (Copilot, CodeQL) must be waited for. Merge conflicts possible if `main` has changed since branch creation. |
| **Events** | **post-assignment-complete:** `validate-assignment-completion`, then `report-progress` |

---

### 3.8 Post-Script Event: Apply `orchestration:plan-approved` Label

| Field | Content |
|---|---|
| **Event** | `post-script-complete` |
| **Action** | Locate the application plan issue created during `create-app-plan` (recorded as `#initiate-new-repository.create-app-plan`) and apply the `orchestration:plan-approved` label to signal readiness for epic creation |
| **Prerequisites** | All assignments and post-assignment events completed successfully |
| **Dependencies** | Plan issue from `create-app-plan` |

---

## 4. Sequencing Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ EVENT: pre-script-begin                                                     │
│   └─ create-workflow-plan  ← (THIS ASSIGNMENT)                             │
├─────────────────────────────────────────────────────────────────────────────┤
│ ASSIGNMENT 1: init-existing-repository                                      │
│   ├─ Create branch: dynamic-workflow-project-setup                         │
│   ├─ Import branch protection ruleset                                       │
│   ├─ Create GitHub Project (Board)                                          │
│   ├─ Import labels from .github/.labels.json                                │
│   ├─ Rename workspace/devcontainer files                                    │
│   └─ Create PR (#pr_num) → main                                            │
│   └── EVENT: post-assignment-complete                                       │
│       ├─ validate-assignment-completion                                     │
│       └─ report-progress                                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│ ASSIGNMENT 2: create-app-plan                                               │
│   ├─ EVENT: pre-assignment-begin → gather-context                          │
│   ├─ Analyze plan_docs/ (Implementation Spec, Architecture Guide, etc.)     │
│   ├─ Create Application Plan GitHub Issue                                   │
│   ├─ Create milestones (Phase 1, Phase 2, Phase 3)                         │
│   ├─ Link issue to GitHub Project                                           │
│   └─ Apply labels (planning, documentation)                                 │
│   └── EVENT: post-assignment-complete                                       │
│       ├─ validate-assignment-completion                                     │
│       └─ report-progress                                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│ ASSIGNMENT 3: create-project-structure                                      │
│   ├─ Create Python project structure (pyproject.toml, src/, tests/)         │
│   ├─ Create Dockerfile, docker-compose.yml                                  │
│   ├─ Create CI/CD workflows (SHA-pinned actions)                            │
│   ├─ Create documentation (README, docs/)                                   │
│   ├─ Create .ai-repository-summary.md                                       │
│   └─ Commit and push to branch                                              │
│   └── EVENT: post-assignment-complete                                       │
│       ├─ validate-assignment-completion                                     │
│       └─ report-progress                                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│ ASSIGNMENT 4: create-agents-md-file                                         │
│   ├─ Gather project context from existing docs                              │
│   ├─ Validate build/test/lint commands                                      │
│   ├─ Draft AGENTS.md (agent-focused)                                        │
│   └─ Commit and push to branch                                              │
│   └── EVENT: post-assignment-complete                                       │
│       ├─ validate-assignment-completion                                     │
│       └─ report-progress                                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│ ASSIGNMENT 5: debrief-and-document                                          │
│   ├─ Create 12-section debrief report                                       │
│   ├─ Save execution trace                                                   │
│   ├─ Review with stakeholder                                                │
│   └─ Commit and push to branch                                              │
│   └── EVENT: post-assignment-complete                                       │
│       ├─ validate-assignment-completion                                     │
│       └─ report-progress                                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│ ASSIGNMENT 6: pr-approval-and-merge                                         │
│   ├─ Phase 0:   Pre-flight (auth, permissions)                              │
│   ├─ Phase 0.5: CI verification + remediation loop (max 3 attempts)        │
│   ├─ Phase 0.75: Code review delegation + auto-reviewer wait                │
│   ├─ Phase 1:   Resolve review comments                                     │
│   ├─ Phase 2:   Secure approval (self-approval OK for setup PR)             │
│   ├─ Phase 3:   Merge PR → delete branch → close issues                    │
│   └── EVENT: post-assignment-complete                                       │
│       ├─ validate-assignment-completion                                     │
│       └─ report-progress                                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│ EVENT: post-script-complete                                                 │
│   └─ Apply orchestration:plan-approved label to plan issue                  │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Open Questions

### 5.1 Application Template File

The `create-app-plan` assignment expects a file at `plan_docs/ai-new-app-template.md`. This file does not exist. The **OS-APOW Implementation Specification v1.2** appears to serve as the primary application specification. Should the agent treat the Implementation Specification as the app template, or should a separate `ai-new-app-template.md` be created first?

### 5.2 global.json

The repository root contains `global.json` (a .NET SDK version pinning file from the template). The Implementation Specification explicitly states this file is unnecessary for the Python project. Should it be removed during `create-project-structure`, or left in place since it doesn't interfere?

### 5.3 Existing AGENTS.md

The repository already has an `AGENTS.md` at the root with extensive orchestration infrastructure instructions (opencode, devcontainers, workflows, MCP servers). The `create-agents-md-file` assignment will create a new `AGENTS.md` for the Python project. Should the existing orchestration infrastructure content be merged into the new file, or moved to a separate location?

### 5.4 Reference Implementation Code

The `plan_docs/` directory contains reference Python implementations (`orchestrator_sentinel.py`, `notifier_service.py`, `src/models/`, `src/queue/`). During `create-project-structure`, should this code be copied directly into the project structure, or should it remain as reference material with new implementation files created from scratch?

### 5.5 Branch Protection Ruleset Import

The `init-existing-repository` assignment requires importing from `.github/protected-branches_ruleset.json` using `GH_ORCHESTRATION_AGENT_TOKEN`. If this PAT token is not available in the environment, this step will fail. Is this token configured for this repository?

### 5.6 Interactive Report HTML

The `interactive-report.html` in `plan_docs/` is a React-based presentation dashboard for the architecture. Should this be preserved in the final project structure, moved to `docs/`, or excluded from the implementation?

---

*End of Workflow Execution Plan*
