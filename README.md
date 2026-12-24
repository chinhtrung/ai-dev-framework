# MonkeyRex — Lightweight AI Development Framework

<p align="center">
  <img src="assets/monkeyrex-march.gif" alt="MonkeyRex: a monkey riding a friendly green T-Rex" width="220" />
</p>

<p align="center"><strong>MonkeyRex — You lead. Your AI agents build.</strong></p>

## 🔌 Start with one prompt

Open your project in Cursor, Codex, Claude Code or another AI coding tool with GitHub access. Paste this prompt and tell your agent what you want to build.

```text
Use https://github.com/chinhtrung/monkeyrex as the development framework
for this project. Follow prompts/master.md and guide me through setup.
```

Your agent checks what’s already there and proposes a plan for your approval. If you’ve already set up MonkeyRex, it picks up where you left off.

## How it works

MonkeyRex gives your lead agent (Master) the instructions to act as an **orchestrator**. Master breaks your goal into issues, assigns work and coordinates testing and independent review.

The workflow is **GitHub-first and provider-agnostic**. Issues describe the goal. Pull requests record changes, test results and next steps so another agent can continue without the original chat.

Move an issue to **Ready** on your GitHub Project board for Master to check dependencies, ownership and capacity. Automatic pickup requires a running coordinator with permission and tools to launch the worker. Otherwise, Master prepares a handoff for a manual start.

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

## Technical reference

- [Worker protocol](docs/worker-protocol.md) · Check provider capabilities and transfer an existing PR

- [Automatic GitHub Project bootstrap](docs/github-projects.md) · Board, issue sync, Ready queue and Worker instructions

- [Master prompt](prompts/master.md) · [Takeover](prompts/takeover.md)
- [Detailed setup](docs/bootstrap.md) · [Project configuration](templates/project-config.yaml)
- [Agent inactivity watchdog](rules/automation.md#agent-inactivity-watchdog) · One PR reminder after 15 minutes of silence, then one owner alert if intervention is needed two hours later. Requires an authorized monitor.
- [Agent rules](AGENTS.md) · [Role prompts](prompts/) · [Core policies](rules/)

## 🤝 Contribute to MonkeyRex

See [CONTRIBUTING.md](CONTRIBUTING.md). Framework contributions require a focused PR of at most 2,000 changed lines and direct maintainer approval.
