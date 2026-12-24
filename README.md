# MonkeyRex — Lightweight AI Development Framework

<p align="center">
  <img src="assets/monkeyrex-march.gif" alt="MonkeyRex: a monkey riding a friendly green T-Rex" width="220" />
</p>

<p align="center"><strong>MonkeyRex — You lead. Your AI agents build.</strong></p>

MonkeyRex turns your existing AI coding agents into a coordinated development team. Start a new project or continue an existing one with the same shared workflow. No extra runtime, SDK or installer required.

## 🔌 Plug in the workflow

Open your project in Cursor, Codex or another AI agent with access to GitHub. Describe what you want to build or achieve, then paste this **one prompt**:

```text
Integrate MonkeyRex (https://github.com/chinhtrung/monkeyrex)
into this project as my development framework.
Read its master prompt (prompts/master.md) and follow its rules.
Inspect the current project and automatically choose Start Fresh,
Takeover, or resume an existing approved MonkeyRex setup.
Preserve existing work and approved settings. Propose the team
and plan, ask only for missing approvals, then coordinate development,
QA and independent review within the approved scope and permissions.
```

That's it. MonkeyRex determines the starting point, proposes the team and workflow, and guides you through the decisions that need your approval.

## How it works

```mermaid
flowchart TD
    Fresh["🌱 Start Fresh<br/>Initialize a new project"] --> Master
    Takeover["🔀 Takeover<br/>Continue an existing project"] --> Master
    Master["MonkeyRex Master<br/>Shared rules &amp; workflow"]
    classDef master fill:#2563eb,stroke:#1d4ed8,color:#fff
    class Master master
```

Both entry paths use the same rules:

- Coordinate work by priority (P0–P3) and difficulty (D1–D4).
- Route models and manage worker capacity within approved limits.
- Prevent duplicate assignments and conflicting changes.
- Enforce QA, CI and verified local fallback when CI did not execute.
- Require independent review and safe, authorized merges.

Existing MonkeyRex projects resume their approved configuration and pinned revision instead of onboarding again.

## Reference

- [Coordinate work from GitHub Projects](docs/github-projects.md) · Optional Ready queue and Cursor worker instructions

MonkeyRex is instruction-driven: actual agent launches, automation and repository writes depend on your runtime capabilities and explicit permissions.

- [Master prompt](prompts/master.md) · [Takeover](prompts/takeover.md)
- [Detailed setup](docs/bootstrap.md) · [Project configuration](templates/project-config.yaml)
- [Agent rules](AGENTS.md) · [Role prompts](prompts/) · [Core policies](rules/)

## 🤝 Contribute to MonkeyRex

See [CONTRIBUTING.md](CONTRIBUTING.md). Framework contributions require a focused PR of at most 2,000 changed lines and direct maintainer approval.
