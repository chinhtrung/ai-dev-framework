# AI Development Framework (ADF)

Version: **1.0.0** · Status: initial reusable policy baseline

A vendor-neutral, repository-driven operating model for AI-assisted software delivery. The framework is actively developed and continuously refined through hands-on experience across personal software projects. Its workflows are iteratively optimized for reliable delivery, effective multi-agent collaboration, maintainability, and efficient use of time and computing resources — without compromising independent verification or quality gates.

## Start here — integrate ADF into a new project

You do not need to copy each rule manually. Open your new or existing product repository in your coding agent (e.g. Cursor or Codex), give it access to this private framework repository and your product requirements, then paste **Prompt 1** below. The agent prepares the project's integration locally; the owner reviews permissions before external automation starts.

### 1. Copy-paste into your main coding agent (bootstrap + orchestrator)

Replace the values in angle brackets. Model names are the exact names or IDs available in your chosen agent runtime; `default` explicitly accepts that runtime's default for that role.

```text
Integrate AI Development Framework (ADF) into this project.

Framework: https://github.com/chinhtrung/ai-dev-framework
Project repository: <OWNER/PROJECT>
Product goal / requirements: <GOAL AND DOC PATHS>
Project profile: <game | web | none>

TEAM OPTIONS (customize as needed)
- Implementation workers: 5 maximum
- Total active agent cap: none (or specify a number)
- Orchestrator: <provider / model, or default>
- Default implementation worker: <provider / model, or default>
- Individual worker overrides: none (e.g. worker-1: <provider / model>)
- QA: <provider / model, or default>
- Independent reviewer: <provider / model, or default>
- PR prefix: [Agent] (e.g. [Cursor])
- Owner update language: <language>
- CI budget: included/free quota only
- Local test fallback: off unless explicitly approved
- Automated merge: off unless explicitly approved

BOOTSTRAP
1. Confirm you are in the named product repository. Resolve the current
   ADF main revision once for this requested adoption, record its full
   commit SHA, and install that immutable revision locally. Do not modify
   the framework repository or silently track a floating branch.
2. Read ADF AGENTS.md and the relevant rules/prompts. Prepare
   .adf/framework/, .adf/project.yaml, and root AGENTS.md.
   Preserve existing instructions and merge them carefully; flag conflicts.
   Copy only needed profiles/templates. Make the rules available to each
   isolated worker. Do not copy nested Git metadata or embed credentials.
3. Inspect actual product docs, architecture, toolchain, tests, issues,
   PRs, dependencies, branch ownership and any CI. Fill the config with
   verified values; ask about missing requirements or permissions rather
   than inventing them. If the repo is empty, propose the initial
   documentation/scaffold and first baseline commit for owner approval.
4. Show the proposed configuration, model assignments, active PR owners,
   dependency-aware first work queue and any runtime limitations. Do not
   push, start external writes, change settings, enable spending, or
   enable merge/automation authority without owner approval.

AFTER OWNER APPROVAL
5. Become the orchestrator using prompts/orchestrator.md. Keep existing
   PR owners, dispatch only supported agents/models within the approved
   caps, and give each actual worker one issue, one branch and an
   isolated workspace. Do not duplicate active work.
6. Supply developer.md and pr-maintenance.md to implementation workers;
   provide QA with qa-engineer.md. Use one logical change per PR,
   maximum 3,000 changed lines, and exact-head regression/CI evidence.
7. Prepare work for an independent reviewer. Never self-approve, merge
   your workers' PRs, bypass protection or push directly to the base.
   If requested agents/models or isolation are unavailable, report it;
   do not silently substitute or pretend agents are running.
```

**Expected result:** a proposed project integration, pinned framework, completed project configuration, and actual first-work plan. Review it, approve the specific changes and permissions, then tell the orchestrator to start. For example: `I approve the proposed initial integration and implementation plan for <OWNER/PROJECT>. Use the approved config and start the available workers. Keep automatic merge and external automation disabled until separately authorized.` Grant any required issue/PR write permissions explicitly in the product configuration and in the actual provider.

### 2. Set up the independent reviewer separately

Use a separate reviewer session or supported persistent reviewer runtime, with independent review responsibility and access to the product repo. Paste:

```text
Act as the independent ADF reviewer for <OWNER/PROJECT> only.

Read the project's AGENTS.md, .adf/project.yaml and pinned ADF revision.
Follow prompts/reviewer.md, rules/code-review.md, rules/testing-and-ci.md,
rules/merge-policy.md and rules/automation.md.

Read actual PR/head/base, linked issue, diff and all review threads,
then verify exact-head CI and required test evidence yourself.
Post marked English COMMENT reviews only within approved permissions.
Use inline P0-P3 findings; avoid duplicates and review changed evidence.
Hold if any gate fails or required data is missing.

Respect the configured PR prefix and repository allowlist. Remain
read-only unless I explicitly grant write authority. Automated merge
stays off unless explicitly authorized for this repo and all ADF gates
pass. Never self-approve or bypass branch protection.

If supported, propose a persistent webhook reviewer and separate
periodic catch-up using the configured intervals. Do not enable them
without approval or claim background monitoring without actual support.
```

### 3. Customize without rewriting the framework

Edit the product's `.adf/project.yaml`, not the upstream ADF rules. Review configuration changes with the owner before dispatching agents.

| Option | Default | Customize |
| --- | --- | --- |
| Concurrent implementation workers | 5 | `team.max_implementation_workers` |
| Total concurrent agent cap (all roles) | Not set | `team.max_total_agents` |
| Model/provider for each role | Owner-selected | `team.role_models` |
| Specific worker model/provider | Role default | `team.worker_model_overrides` |
| PR/issue prefix and reviewer label | `[Agent]` / `[ADF Reviewer]` | `naming` |
| Product test commands/toolchain | Project-specific | `testing` |
| CI quota fallback | Off | `ci.local_fallback_enabled` |
| Reviewer writes / merge | Off | `authority` + actual platform permissions |
| Webhook / catch-up / active polling | 10-min grace / hourly / 5 min | `automation` (runtime installation required) |

For example, use three implementation workers, set a default worker model, and override worker-2 with another approved model. Or reserve a higher-capability model for the reviewer and a different model for QA. Exact availability depends on each runtime; a configured model is a preference/requirement, not proof that it can be launched. No silent fallback.

See the [configuration template](templates/project-config.yaml), [setup guide](docs/bootstrap.md), and [acceptance scenarios](docs/acceptance-scenarios.md). Once onboarding is approved, each later session can start simply with: `Read AGENTS.md and .adf/project.yaml, follow the pinned ADF rules, and continue the existing issue/PR queue as the assigned role.`

## The operating model

```mermaid
flowchart TD
    Owner["Project Owner<br/>Product vision · Requirements · Authorization"]
    Orchestrator["AI Orchestrator<br/>Assignments · Dependencies · Progress"]
    subgraph Workers["Parallel implementation — 5 workers by default"]
        direction LR
        A1["Agent 1"]
        A2["Agent 2"]
        A3["Agent 3"]
        A4["Agent 4"]
        A5["Agent 5"]
    end
    QA["QA & Testing<br/>Regression · E2E · CI · Exact-head evidence"]
    Review["Independent Reviewer<br/>Code review · Quality gates · Safe merge"]
    Main["Main Branch"]

    Owner --> Orchestrator
    Orchestrator --> A1 & A2 & A3 & A4 & A5
    A1 & A2 & A3 & A4 & A5 --> QA
    QA --> Review
    Review -->|All gates pass and merge authorized| Main
    Review -.->|Fixes or evidence required| Orchestrator

    classDef owner fill:#334155,stroke:#64748b,color:#ffffff
    classDef coordinator fill:#2563eb,stroke:#1d4ed8,color:#ffffff
    classDef worker fill:#374151,stroke:#6b7280,color:#ffffff
    classDef qa fill:#0f766e,stroke:#115e59,color:#ffffff
    classDef reviewer fill:#7c3aed,stroke:#6d28d9,color:#ffffff
    classDef main fill:#15803d,stroke:#166534,color:#ffffff
    class Owner owner
    class Orchestrator coordinator
    class A1,A2,A3,A4,A5 worker
    class QA qa
    class Review reviewer
    class Main main
```

Each implementation worker owns an independent issue, internal branch, and isolated workspace. The reviewer sends unresolved work back to its existing owner through the orchestrator; only independently verified, authorized changes reach the target branch.


1. The **owner** defines product intent, grants explicit authority and sets the budget.
2. The **orchestrator** maintains a dependency-aware issue queue and assigns up to five implementation workers by default.
3. Each **developer** owns one issue/PR and one isolated branch/worktree; existing PRs come first.
4. **QA** verifies the required acceptance criteria and publishes reproducible evidence for the exact commit.
5. An **independent reviewer** reviews, comments and, only when explicitly authorized and all gates pass, merges using an expected head SHA.
6. Event-driven review plus periodic catch-up avoids missed commits and completed checks.

A role is a responsibility, not a particular vendor, model or necessarily a separate continuously running process. A developer cannot independently approve their own changes. If the runtime cannot support a required operation, hold and report the gap.

## Core policy

| Policy | Purpose |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Mandatory entry point and authority boundaries |
| [Development](rules/development.md) | Work lifecycle, minimal changes, evidence |
| [Architecture](rules/architecture.md) | Contracts, modularity and design ownership |
| [Issue management](rules/issue-management.md) | One verified concern per actionable issue |
| [Pull requests](rules/pull-request.md) | One logical change, maximum 3,000 lines |
| [Code review](rules/code-review.md) | Independent, precise, incremental review |
| [Testing and CI](rules/testing-and-ci.md) | Exact-head tests, quota-safe fallback |
| [Merge policy](rules/merge-policy.md) | Fail-closed, expected SHA, no bypass |
| [Parallel agents](rules/parallel-agents.md) | Five workers, branch/worktree isolation |
| [Automation](rules/automation.md) | Webhook, catch-up, deduplication |
| [Security and governance](rules/security-and-governance.md) | Trust boundaries, owner-only exceptions |

## Reusable templates

- [Issue](templates/issue.md)
- [Pull request](templates/pull-request.md)
- [Test evidence](templates/test-evidence.md)
- [Project configuration](templates/project-config.yaml)
- [Project AGENTS.md](templates/project-AGENTS.md)
- [Reviewer decision](templates/reviewer-decision.md)

## What this repository does not do

It does not install agents, start GitHub Actions, grant merge permissions, or activate automations by itself. The generic defaults are conservative: automated write and merge authority must be explicitly granted for a named product repository. Project-specific requirements, billing arrangements, and one-time exceptions do not carry over between projects.

Use this baseline, adapt project-specific commands, keep evidence honest, and version policy changes through independent review.
