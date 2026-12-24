# MonkeyRex — Lightweight AI Development Framework

<p align="center">
  <img src="assets/monkeyrex-march.gif" alt="MonkeyRex: a monkey riding a friendly green T-Rex" width="220" />
</p>

<p align="center"><strong>GitHub-first. AI provider-agnostic.</strong></p>

**Keep your project moving when you switch coding agents.** MonkeyRex gives your team a shared workflow for GitHub Issues, Projects and pull requests. A new worker can pick up the same branch, see what passed and find the next open review thread without access to the previous agent’s chat.

Use the prompts with your existing tools. Automatic pickup requires a running coordinator and an authorized way to launch the selected provider.

## 🔌 Plug in the workflow

Open your project in Cursor, Claude Code, Codex or another coding agent with access to GitHub. Describe what you want to build or achieve, then paste this **one prompt**:

```text
Integrate MonkeyRex (https://github.com/chinhtrung/monkeyrex)
into this project as my development framework.
Read its master prompt (prompts/master.md) and follow its rules.
Inspect the current project and automatically choose Start Fresh,
Takeover, or resume an existing approved MonkeyRex setup.
Preserve existing work and approved settings. Bootstrap or reuse a
GitHub Project for this repository, reconcile existing issues and PRs,
and propose any missing backlog from approved requirements. Ask only
for missing approvals, then perform the authorized setup and coordinate
Ready work, QA and independent review within approved limits.
Keep handoffs on GitHub. Tell me which providers support automatic
pickup in this environment and which require a manual start.
```

On first use, Master proposes the board, backlog and team together. Once authorized, it uses available GitHub tools to create or reuse the Project and sync approved issues. Move a task to **Ready** for the coordinator to check dependencies, ownership and capacity.

## How it works

```mermaid
flowchart TD
    Issue["GitHub Issue · scope and acceptance"] --> Queue["GitHub Projects · Ready"]
    Queue --> Master["Master checks ownership, model and budget"]
    Master -->|Verified launch or manual handoff| Worker["One assigned worker"]
    Worker --> PR["Pull request · changes and test evidence"]
    PR --> Review["Independent review"]
    Review -->|Changes requested| Worker
    Review -->|All gates pass| Merge["Authorized merge"]
```

**Switching providers mid-task?** If a worker runs out of quota, Master keeps the reservation, verifies the old worker has stopped and hands the existing PR to an approved replacement. If the old session is unreachable, the task stays on hold until ownership is clear. [See a worked example](docs/worker-protocol.md#example).

Fresh projects and existing teams use the same rules:

- Coordinate work by priority (P0–P3) and difficulty (D1–D4).
- Route models and manage worker capacity within approved limits.
- Prevent duplicate assignments and conflicting changes.
- Enforce QA, CI and verified local fallback when CI did not execute.
- Require independent review and safe, authorized merges.

Existing MonkeyRex projects resume their approved configuration and pinned revision instead of onboarding again.

## Reference

- [Worker protocol](docs/worker-protocol.md) · Check provider capabilities and transfer an existing PR

- [Automatic GitHub Project bootstrap](docs/github-projects.md) · Board, issue sync, Ready queue and Worker instructions

- [Master prompt](prompts/master.md) · [Takeover](prompts/takeover.md)
- [Detailed setup](docs/bootstrap.md) · [Project configuration](templates/project-config.yaml)
- [Agent inactivity watchdog](rules/automation.md#agent-inactivity-watchdog) · One PR reminder after 15 minutes of silence, then one owner alert if intervention is needed two hours later. Requires an authorized monitor.
- [Agent rules](AGENTS.md) · [Role prompts](prompts/) · [Core policies](rules/)

## 🤝 Contribute to MonkeyRex

See [CONTRIBUTING.md](CONTRIBUTING.md). Framework contributions require a focused PR of at most 2,000 changed lines and direct maintainer approval.
