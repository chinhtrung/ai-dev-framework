# AI Development Framework (ADF)

Version: **1.0.0** · Status: initial reusable policy baseline

A vendor-neutral, repository-driven operating model for AI-assisted software delivery. The framework is actively developed and continuously refined through hands-on experience across personal software projects. Its workflows are iteratively optimized for reliable delivery, effective multi-agent collaboration, maintainability, and efficient use of time and computing resources — without compromising independent verification or quality gates.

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

## Quick start for a new project

1. Create or choose a product repository. Keep this framework repository separate.
2. Pin an immutable revision of ADF (full commit SHA or a deliberately managed version tag resolved to a SHA). Do not silently track a moving branch.
3. Copy [the project configuration template](templates/project-config.yaml) into your product repository as `.adf/project.yaml` and fill in **every** required field. Copy [the project AGENTS template](templates/project-AGENTS.md) to its root `AGENTS.md`; install or make the pinned ADF rules available locally. Establish the product requirements, architecture, acceptance tests, commands, and approved budget.
4. Choose a [game](profiles/game-development.md) or [web](profiles/web-development.md) profile if relevant. Profiles supplement, not override, the core gates.
5. Start the [orchestrator](prompts/orchestrator.md), furnish the [developer](prompts/developer.md) and [maintenance](prompts/pr-maintenance.md) prompts to workers, and configure an independent [reviewer](prompts/reviewer.md) and [QA](prompts/qa-engineer.md).
6. Bind real repository permissions and supported tools to each role. Configure webhook and periodic review independently if supported; prompts alone do not provision background processes, accounts, branch protection or CI.

See [bootstrap and runtime setup](docs/bootstrap.md) and [acceptance scenarios](docs/acceptance-scenarios.md).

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
