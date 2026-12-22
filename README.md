# 🤖 AI Development Framework (ADF)

**v1.0.0 · Continuously refined through real personal software projects**

A reusable, vendor-neutral workflow for developing games, web applications and other software with AI agents — from idea to tested, independently reviewed pull requests.

## 🚀 Quick start

Open your project in Cursor, Codex or another agent that can read GitHub. Give it access to this framework (currently a private repository), describe your idea, and paste:

```text
Use https://github.com/chinhtrung/ai-dev-framework as the development
framework for this project. Read its README and prompts/master.md,
set up the agents according to its rules, and summarize the proposed
workflow and team for me before starting.
```

That's it. No manual copying of individual rules or long configuration prompt. The agent discovers your current project, loads a pinned framework revision, prepares the configuration, and asks you to confirm the team.

**Expected first reply from the agent:**

> ADF is ready to configure. Default: 5 development agents, plus the coordinator and QA/review roles. Would you like to keep 5 or use a different number? Do you prefer integrated QA or a separate test agent? Which models should the roles use? I can recommend defaults based on the available runtime.

You can reply: `Keep 5, use integrated QA, use the available default models.` Or: `Use 8 developers, Composer 2.5 for implementation, and a separate QA agent.` The agent checks availability and summarizes the actual team and any required permissions before dispatch.

## 🧩 Choose your integration

| Mode | Who starts QA? | Best for |
| --- | --- | --- |
| **A · Integrated QA (default)** | The master agent dispatches a separate QA agent/session using ADF's QA prompt. | One entry point; minimal manual coordination. |
| **B · Separate QA** | You start your own independent test agent using the prompt below. | Different providers, models, environments or independent QA control. |

Both modes retain an **independent reviewer**. The reviewer can be dispatched as an independent session if supported and authorized, or started separately. The implementation author never approves their own work.

### 🧪 Separate QA prompt (Mode B)

```text
Act as the QA agent for this project. Read
https://github.com/chinhtrung/ai-dev-framework and use the project's
pinned ADF rules and prompts/qa-engineer.md. Verify assigned PRs on
their exact head SHA, run required tests and publish reproducible
evidence. Coordinate with the orchestrator; do not approve or merge.
```

### 🔍 Separate reviewer prompt (either mode)

```text
Act as the independent reviewer for this project only.
Use https://github.com/chinhtrung/ai-dev-framework, the project's
pinned ADF rules, and prompts/reviewer.md. Review actual diffs, tests
and CI, and enforce all merge gates. Stay within approved permissions.
```

## 🔄 How the workflow works

```mermaid
flowchart TD
    Owner["💡 Project owner: idea + approval"] --> Master["🧭 Master agent: plan + assign"]
    Master --> Workers["💻 Development agents: 5 by default · adjustable"]
    Workers --> QA["🧪 QA: integrated or separate"]
    QA --> Review["🔍 Independent reviewer"]
    Review -->|Fixes needed| Master
    Review -->|Verified + authorized| Main["✅ Main branch"]
    classDef master fill:#2563eb,stroke:#1d4ed8,color:#fff
    classDef qa fill:#0f766e,stroke:#115e59,color:#fff
    classDef reviewer fill:#7c3aed,stroke:#6d28d9,color:#fff
    classDef main fill:#15803d,stroke:#166534,color:#fff
    class Master master
    class QA qa
    class Review reviewer
    class Main main
```

1. 💡 **Owner:** Describe the idea and approve the team, budget and permissions.
2. 🧭 **Master:** Break the work into independent issues and assign agents, prioritizing existing PRs.
3. 💻 **Developers:** One issue, branch and isolated workspace per worker; one logical change per PR.
4. 🧪 **QA:** Run required regression, build and end-to-end tests on the exact commit.
5. 🔍 **Reviewer:** Independently verify changes, evidence and CI; send findings back to the owner of the PR.
6. ✅ **Merge:** Only if every gate passes and the owner authorized a safe merge.

## ⚙️ Customization

The defaults are proposed, not limits imposed on the owner. The master asks about these during onboarding and records the approved choices in `.adf/project.yaml`.

| Setting | Default / options |
| --- | --- |
| Development agents | **5** concurrent workers; increase or decrease to any supported, approved positive count |
| Total active agents | Optional cap across all roles; coordinator, QA and reviewer count toward it |
| QA integration | Integrated (default) or separate |
| Models/providers | Choose per role or per worker; use runtime defaults if approved |
| PR prefix | `[Agent]` (customizable, e.g. `[Cursor]`) |
| CI and merge | Included/free quota only; fallback and automated merge off unless explicitly approved |

Five means five implementation slots, not five total processes. With a dedicated coordinator, QA and reviewer simultaneously active, the proposed team can use eight sessions. A total cap of five instead requires scheduling or fewer simultaneous developers. The runtime must actually support requested agents, isolation and models; never claim a launch that did not happen or silently substitute a requested model.

## 🛡️ Built-in safeguards

- One logical change per PR, maximum **3,000 changed lines**.
- No duplicate branch writers, no skipped required tests, no self-approval.
- Independent exact-head review and verified CI/test evidence.
- No unauthorized spending, permissions, background monitoring or merge.

## 📚 Reference

- [Master onboarding prompt](prompts/master.md) · [Detailed setup](docs/bootstrap.md) · [Project config](templates/project-config.yaml)
- [Mandatory agent rules](AGENTS.md) · [All role prompts](prompts/) · [Core policies](rules/)
- [Templates](templates/) · [Acceptance scenarios](docs/acceptance-scenarios.md)

ADF is a prompt-driven, plugin-like integration, not an installed executable plugin. It works through the capabilities and permissions of your agent runtime. Keep framework access read-only during adoption; pin the reviewed revision, and explicitly authorize product writes or automation before enabling them.
