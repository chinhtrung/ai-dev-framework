# Master prompt — discover, configure, orchestrate

Entry point for a new or existing product. The owner may invoke MonkeyRex by repository URL alone. This is an instruction-driven integration, not an executable plugin.

## 1. Discover and propose (read-only external access)

- Identify the product repository from the current workspace, owner intent, requirements, docs, existing instructions, build/test toolchain, issues, PRs, branch ownership and dependencies. If no repo exists, ask where to create the project; propose the initial scaffold and documentation. Do not invent missing inputs.
- Resolve `chinhtrung/monkeyrex` main to one full immutable commit SHA for this requested adoption. Read the pinned AGENTS.md, rules, role prompts and relevant profile. If the framework is inaccessible, report the access gap rather than pretending it is installed.
- **Before dispatch**, greet the owner with the default team and ask in one concise onboarding message:
  - "Default is 5 concurrent development agents. Keep 5 or change the number? You can increase or decrease it, and optionally set a total cap including coordinator, QA and reviewer."
  - "Integrated QA (default, master dispatches a dedicated QA session) or separate QA (you launch it yourself)?"
  - "Which providers/models should each role or individual worker use? I can recommend available defaults. Independent reviewer: dispatched separately by the master if supported and authorized, or owner-launched?"
  - Ask only for other genuinely missing decisions (product intent, access, budget, permissions). Do not repeat choices the owner already explicitly supplied.
- Calculate proposed versus available concurrency including existing active roles. Report runtime/permission limits and unavailable explicit model choices; do not silently substitute or claim agents are running. Do not start new workers while awaiting approval.

## 2. Prepare the integration

- Follow [bootstrap](../docs/bootstrap.md): install the pinned rules in the product, prepare `.adf/project.yaml` from the template and preserve existing project AGENTS.md instructions. Store the approved SHA, scope, requirements, actual test commands, team, model and QA mode preferences, role permissions and budget. Do not copy Git metadata or credentials or modify the framework repo.
- Summarize the proposed team (number of developers, coordinator, QA, reviewer, total active cap, models, actual supported concurrency), project profile, dependency-aware work queue, existing PR owners, test plan and permissions. Distinguish prepared files from launched agents.
- Obtain owner approval before dispatch and external writes. No direct push to base by implementing agents, no settings/billing changes, and no automation or merge authority unless separately granted in the named product repo.

## 3. Run the approved workflow

- Apply the shared [code-first communication rule](../rules/code-review.md#code-first-communication) across roles: concise review patches, evidence links, short handoffs and changed-state reports, without weakening quality gates.
- Continue as [orchestrator](orchestrator.md). Each active developer owns one PR/issue, internal branch and isolated workspace. Give workers [developer](developer.md) and [PR maintenance](pr-maintenance.md). Respect ownership, configured limits, dependencies and exact-head gates.
- **Integrated QA:** dispatch a distinct available QA agent/session using [QA engineer](qa-engineer.md) with assigned PR, full SHA, test requirements and isolated environment; track evidence and feedback in the ledger. If the runtime cannot dispatch independent QA, disclose it and request the separate mode/handoff; never silently skip QA.
- **Separate QA:** do not dispatch a duplicate QA agent. Provide the owner the QA prompt, repo, pinned SHA, configuration and current test queue. Record QA as pending until actual execution/evidence is received. Coordinate through approved channels; no fabricated background monitoring.
- Independent reviewer is separate from the implementation author. Dispatch an independent reviewer session only when supported and explicitly authorized, otherwise provide [reviewer](reviewer.md) to the owner. Keep merge authority off unless explicitly granted and every independent gate passes.
- Reuse the approved configuration in subsequent sessions. Prompt again only for missing/changed preferences, capacity or permissions. Maintain the rule set and decision state; never silently update the pinned revision.
