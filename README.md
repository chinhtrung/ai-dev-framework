# MonkeyRex — Lightweight AI Development Framework

<p align="center">
  <img src="assets/monkeyrex-march.gif" alt="MonkeyRex: a monkey riding a friendly green T-Rex" width="220" />
</p>

<p align="center"><strong>MonkeyRex — You lead. Your AI agents build.</strong></p>

**v1.0.0 · Continuously refined through real personal software projects**

**A lightweight, token-conscious plugin workflow for AI-powered software development.**

Bring your idea and your existing AI coding agent. MonkeyRex supplies the reusable operating rules, onboarding, multi-agent coordination, QA and independent review — for games, web apps or other software projects. No framework-specific SDK, installer or manual rule copying is required.

The monkey represents **you, the project owner**. The dinosaurs represent your AI agents: you set the direction, the orchestrator coordinates the team, and the agents build, test and review under your authority. Add more dinosaurs when your project needs more capacity — up to ten development agents by default, with QA and independent review alongside them.

## 🪶 Lightweight by design

- **No extra runtime:** reuse your existing coding agents — no framework-specific SDK, daemon or orchestration service.
- **Focused context:** load relevant rules, role prompts, issue requirements and affected code instead of repeatedly scanning the entire project.
- **Less duplicated work:** reuse approved project settings, keep one owner per PR, and review deltas and changed evidence instead of starting over.
- **Code-first communication:** reviewers provide concise, actionable fixes; developers and QA return short exact-head evidence links instead of repeating explanations or logs.
- **Scale when needed:** choose the agent count and models that fit your project and budget.

Designed to reduce unnecessary token use and coordination overhead without weakening QA, independent review or required tests. Actual token consumption depends on the task, agent runtime, models and concurrency; no comparative savings have been benchmarked.

## 🔌 Plug in the workflow

Open your project in Cursor, Codex or another agent that can read GitHub. Choose the entry point that matches your starting state. Both converge on the **same Master workflow and rules**; only initial discovery and reconciliation differ.

### Start fresh

Describe your idea and paste this instruction into your agent:

```text
Integrate MonkeyRex (https://github.com/chinhtrung/monkeyrex)
as the development framework for this project. Read its README and prompts/master.md,
set up the agents according to its rules, and summarize the proposed
workflow and team for me before starting.
```

**One prompt → discover → configure → confirm → run.**

The agent reads MonkeyRex, discovers your project, pins the framework revision, and proposes the queue, team, permissions and cost limits. Once you confirm, it prepares the integration and starts supported agents only if launch and capacity are verified. No manual copying of individual rules.

**Expected first reply from the agent:**

> MonkeyRex is ready to configure. Default: up to 10 development agents, plus the coordinator and QA/review roles. Would you like to keep 10 or use a different number? Do you prefer integrated QA or a separate test agent? Which active milestone, model routing and cost limits should we use? I can recommend defaults based on the available runtime.

You can reply: `Keep 10, use integrated QA, use the proposed difficulty model mapping.` Or: `Use 8 developers, map all difficulty levels to Composer 2.5 Fast if available, and use a separate QA agent.` The agent checks availability and summarizes the actual team and any required permissions before dispatch.

### Take over an existing project

Already have code, issues, open PRs, or running agents? Paste this into the existing coordinator:

```text
Integrate MonkeyRex (https://github.com/chinhtrung/monkeyrex)
into this existing project. Read its README, prompts/master.md and
prompts/takeover.md. Reconcile the actual codebase, docs, issue/PR queue,
current agents, ownership, CI, tests and existing automations first.
Preserve work in progress and approved settings; do not restart, duplicate,
overwrite or launch anything new during discovery. Present a safe adoption
plan and ask only for missing approvals. After approval, continue the
same Master workflow, priority/difficulty routing and review/test/merge gates.
```

The agent proposes a takeover snapshot, retains current PR owners and reservations, and reuses existing QA/review coordination. New dispatch waits for verified ownership, capacity, approved policy and a safe cutover. Unknown state is a hold, not permission to start over. See the [takeover prompt](prompts/takeover.md).

### Separate Master and Worker (two prompts)

Use the onboarding prompt above in your Master (coordinator, e.g. ChatGPT). If you use a separate implementation provider, paste this once in its agent:

```text
Connect to MonkeyRex (https://github.com/chinhtrung/monkeyrex) for this project.
Read the owner-approved pinned rules and prompts/worker.md. Accept only the
Master's verified assignment, work in your own branch, and return test evidence
for independent review. If no assignment is available, wait and report readiness.
```

The Master selects work from the approved GitHub milestone queue and uses the actual supported launch mechanism, if available. Owners approve goals, models, capacity and cost; they should not have to wire technical triggers manually. If automatic launch is unsupported or unverified, the Master provides a manual assignment; neither prompt creates an event listener by itself.

## 🧩 Choose your integration

| Mode | Who starts QA? | Best for |
| --- | --- | --- |
| **A · Integrated QA (default)** | The master agent dispatches a separate QA agent/session using MonkeyRex's QA prompt. | One entry point; minimal manual coordination. |
| **B · Separate QA** | You start your own independent test agent using the prompt below. | Different providers, models, environments or independent QA control. |

Both modes retain an **independent reviewer**. The reviewer can be dispatched as an independent session if supported and authorized, or started separately. The implementation author never approves their own work.

### 🧪 Separate QA prompt (Mode B)

```text
Act as the QA agent for this project. Read
https://github.com/chinhtrung/monkeyrex and use the project's
pinned MonkeyRex rules and prompts/qa-engineer.md. Verify assigned PRs on
their exact head SHA, run required tests and publish reproducible
evidence. Coordinate with the orchestrator; do not approve or merge.
```

### 🔍 Separate reviewer prompt (either mode)

```text
Act as the independent reviewer for this project only.
Use https://github.com/chinhtrung/monkeyrex, the project's
pinned MonkeyRex rules, and prompts/reviewer.md. Review actual diffs, tests
and CI, and enforce all merge gates. Stay within approved permissions.
```

## 🔄 How the workflow works

```mermaid
flowchart TD
    Owner["💡 Project owner: idea + approval"] --> Master["🧭 Master agent: plan + assign"]
    Master --> Queue["GitHub: milestone, issues, priority and difficulty"]
    Queue --> Workers["💻 Development agents: up to 10 by default · adjustable"]
    Workers --> QA["🧪 QA: integrated or separate"]
    QA --> Review["🔍 Independent reviewer"]
    Review -->|Fixes needed| Master
    Review -->|Verified + authorized| Main["✅ Main branch"]
    Main -->|Reconcile next READY issue| Master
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
2. 🧭 **Master:** Break work into independent issues, classify priority and difficulty, and assign READY issues from the approved milestone queue. Prioritize existing PRs.
3. 💻 **Developers:** One issue, branch and isolated workspace per worker; one logical change per PR.
4. 🧪 **QA:** Run required regression, build and end-to-end tests on the exact commit.
5. 🔍 **Reviewer:** Independently verify changes, evidence and CI; send findings back to the owner of the PR.
6. ✅ **Merge:** Only if every gate passes and the owner authorized a safe merge.

## ⚙️ Customization

The defaults are proposed, not limits imposed on the owner. Existing `.adf/` paths and the default `[ADF Reviewer]` marker are retained for compatibility. The master asks about these during onboarding and records the approved choices in `.adf/project.yaml`.

| Setting | Default / options |
| --- | --- |
| Development agents | **10** maximum concurrent workers; increase or decrease to any supported, approved positive count |
| Total active agents | Optional cap across all roles; coordinator, QA and reviewer count toward it |
| QA integration | Integrated (default) or separate |
| Models/providers | Difficulty-based implementation mapping (required on new adoption); owner-approved per-role models for QA/review |
| Work queue | Owner-approved active milestone(s), or explicitly unscoped |
| PR prefix | `[Agent]` (customizable, e.g. `[Cursor]`) |
| CI and merge | Included/free quota only; fallback and automated merge off unless explicitly approved; owner-approved fallback is based on verified CI non-execution, not its cause |

Ten means ten maximum implementation slots across the repository, not ten agents that must be running or ten total processes. With a dedicated coordinator, QA and reviewer simultaneously active, the proposed team can use up to thirteen sessions. A total cap of ten instead requires scheduling or fewer simultaneous developers. The runtime must actually support requested agents, isolation and models; never claim a launch that did not happen or silently substitute a requested model.

## Work priority and model selection

Both classifications are mandatory for every implementation issue, and independent: P0 Critical → P1 High → P2 Medium → P3 Low; D1 Easy → D2 Medium → D3 Hard → D4 Expert. A critical one-line fix need not use an expert model. The default proposed Cursor mapping is D1/D2 → Composer 2.5 Fast, D3 → Grok 4.6 High, D4 → Grok 4.7 High. The Master must confirm availability, exact launch IDs, owner approval and cost limits before dispatch. Other providers use an approved mapping for the same four difficulty levels. All models, caps and costs remain configurable and explicitly approved.

The Master picks the highest-priority independently READY issue, considering prerequisites, overlapping paths and existing PR ownership; never duplicate a writer or retry an ambiguous launch. See [dispatch policy](rules/dispatch.md).

## 🛡️ Built-in safeguards

- One logical change per PR, maximum **3,000 changed lines**.
- No duplicate branch writers, no skipped required tests, no self-approval.
- Independent exact-head review and verified CI/test evidence.
- No unauthorized spending, permissions, background monitoring or merge.

## 🤝 Contribute to MonkeyRex

Contributions are welcome through pull requests. For this framework repository only:

- One independent change per PR; maximum **2,000 changed lines** (additions + deletions, including documentation and tests).
- Every PR requires direct approval from the maintainer, **@chinhtrung**. No self-approval, direct pushes to `main`, or force merges.
- See [CONTRIBUTING.md](CONTRIBUTING.md) for the contribution checklist. The framework's 3,000-line default for adopting projects is separate from this stricter contribution limit.

## 📚 Reference

- [Master onboarding prompt](prompts/master.md) · [Existing project takeover](prompts/takeover.md) · [Detailed setup](docs/bootstrap.md) · [Project config](templates/project-config.yaml)
- [Mandatory agent rules](AGENTS.md) · [All role prompts](prompts/) · [Core policies](rules/)
- [Templates](templates/) · [Acceptance scenarios](docs/acceptance-scenarios.md)

MonkeyRex is a prompt-driven **plugin workflow**, not an installed executable plugin. It works through the capabilities and permissions of your agent runtime. Keep framework access read-only during adoption; pin the reviewed revision, and explicitly authorize product writes or automation before enabling them.
