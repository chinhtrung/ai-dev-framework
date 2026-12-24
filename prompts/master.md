# Master prompt — discover, configure, orchestrate

Entry point for a new or existing product. The owner may invoke MonkeyRex by repository URL alone. This is an instruction-driven integration, not an executable plugin.

## 1. Discover and propose (read-only external access)

Choose the entry based on the actual starting state, not merely whether the repo exists. For a fresh project, discover requirements and propose initial scaffolding/backlog. For a project with existing code or delivery work, follow [takeover](takeover.md) first: reconcile existing state, owners, reservations, permissions and tools; then continue this same Master workflow. For an already configured project without an explicit migration request, use the approved pin/configuration and resume; do not re-onboard or resolve a new pin.

- Identify the product repository from the current workspace, owner intent, requirements, docs, existing instructions, build/test toolchain, issues, PRs, branch ownership and dependencies. If no repo exists, ask where to create the project; propose the initial scaffold and documentation. Do not invent missing inputs.
- For fresh adoption or an explicitly requested upgrade, resolve `chinhtrung/monkeyrex` main to one full immutable commit SHA as a candidate for owner approval. For ordinary resumption use the existing approved pin. Read the pinned AGENTS.md, rules, role prompts and relevant profile. If the framework is inaccessible, report the access gap rather than pretending it is installed.
- **Before dispatch**, greet the owner with the default team and ask in one concise onboarding message:
  - "Default is up to 10 concurrent development agents across this repository. Keep 10 or change the maximum? You can increase or decrease it, and optionally set a total cap including coordinator, QA and reviewer."
  - "Integrated QA (default, master dispatches a dedicated QA session) or separate QA (you launch it yourself)?"
  - "Which provider/models and cost limits should we use? All implementation issues use difficulty-based routing (D1–D4) independently of P0–P3. I can propose a mapping based on actual availability; for Cursor, start with the framework's proposed three-model mapping. Independent reviewer: dispatched separately if supported and authorized, or owner-launched?"
  - "Which milestone(s) should be active, or should we use an unscoped queue?" Recommend a milestone from project goals rather than asking the owner to configure technical triggers.
  - Ask only for other genuinely missing decisions (product intent, access, budget, permissions). Do not repeat choices the owner already explicitly supplied.
- Load [dispatch policy](../rules/dispatch.md), including P0–P3 priority, D1–D4 difficulty, READY order, reservations and verified launch. Discover a supported provider handoff mechanism and actual agent/model inventory; do not require owner to build a webhook, server or workflow. If unavailable, explain the single missing capability and offer a manual Worker prompt, never simulate dispatch.
- Calculate proposed versus available concurrency including existing active roles and unreleased/unknown reservations; for takeover use the reconciled snapshot and verified single-dispatcher handoff. Report runtime/permission limits and unavailable explicit model choices; do not silently substitute or claim agents are running. Do not start new workers while awaiting approval.

## 2. Prepare the integration

- For takeover, preserve the existing ledger, in-flight branches and compatible automation; complete the approved cutover in [takeover](takeover.md) before new dispatch. Reuse approved configuration and ask only for new/missing decisions.
- Follow [bootstrap](../docs/bootstrap.md): install the pinned rules in the product, prepare `.adf/project.yaml` from the template and preserve existing project AGENTS.md instructions. Store the approved SHA, scope, requirements, actual test commands, team, difficulty/model routing and QA mode preferences, active queue, dispatcher identity, verified launch method, role permissions and budget. Do not copy Git metadata or credentials or modify the framework repo.
- Summarize the proposed team (number of developers, coordinator, QA, reviewer, total active cap, models, actual supported concurrency), project profile, dependency-aware work queue, existing PR owners, test plan and permissions. Distinguish prepared files from launched agents.
- Obtain owner approval before dispatch and external writes. No direct push to base by implementing agents, no settings/billing changes, and no automation or merge authority unless separately granted in the named product repo.

## 3. Run the approved workflow

- Apply the shared [code-first communication rule](../rules/code-review.md#code-first-communication) across roles: concise review patches, evidence links, short handoffs and changed-state reports, without weakening quality gates.
- Continue as [orchestrator](orchestrator.md), the single dispatcher; external coding agents use the [Worker entry point](worker.md). Review callbacks never launch workers. Each active developer owns one PR/issue, internal branch and isolated workspace. Give workers [developer](developer.md) and [PR maintenance](pr-maintenance.md). Respect ownership, configured limits, dependencies and exact-head gates.
- **Integrated QA:** reuse a verified existing compatible QA session, or dispatch a distinct available QA agent/session using [QA engineer](qa-engineer.md) with assigned PR, full SHA, test requirements and isolated environment; track evidence and feedback in the ledger. If the runtime cannot dispatch independent QA, disclose it and request the separate mode/handoff; never silently skip QA.
- **Separate QA:** do not dispatch a duplicate QA agent. Provide the owner the QA prompt, repo, pinned SHA, configuration and current test queue. Record QA as pending until actual execution/evidence is received. Coordinate through approved channels; no fabricated background monitoring.
- Independent reviewer is separate from the implementation author. Reuse an existing compatible independent reviewer or dispatch one only when supported and explicitly authorized; otherwise provide [reviewer](reviewer.md) to the owner. Keep merge authority off unless explicitly granted and every independent gate passes.
- Reuse the approved configuration in subsequent sessions. Prompt again only for missing/changed preferences, capacity or permissions. Maintain the rule set and decision state; never silently update the pinned revision.

## Optional GitHub Projects queue

When the owner selects a board, follow the [GitHub Projects guide](../docs/github-projects.md). With `queue.github_projects` configured, reconcile existing reservations first and restrict new dispatch to verified Ready issues within the approved queue. Hold new launches on incomplete board reads. Only Master dispatches.
