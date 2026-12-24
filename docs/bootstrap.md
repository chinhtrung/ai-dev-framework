# Bootstrap and runtime setup

MonkeyRex is text policy. Its files do not run or authorize agents on their own.

## First-time copy-paste onboarding
Start with the short [Quick start prompt in the README](../README.md#-plug-in-the-workflow) and follow [prompts/master.md](../prompts/master.md). The coding agent prepares the integration in the product repository, identifies missing inputs, and presents the plan before the owner grants external write/merge/automation authority. Keep the framework repo read-only during adoption.

## Existing project adoption

For a live project, start with the [takeover prompt](../prompts/takeover.md) before preparing integration. Preserve the existing code, durable ownership ledger, worktrees, PR owners, approved settings and compatible QA/review automation. Reconcile actual runtime state and agree on a safe single-dispatcher cutover; do not launch duplicates or silently migrate an existing pin. After approval use the same setup and delivery gates below as a fresh project.

## Owner setup
1. Choose an immutable MonkeyRex revision (resolve the GitHub commit to full SHA). Make the framework readable to each authorized agent, or copy the reviewed files into your project; do not embed tokens in prompts/repository.
2. Install `AGENTS.md`, `rules/`, `prompts/`, `docs/`, applicable profiles and templates into `.adf/framework/` in the product repository, or use an equivalent read-only checkout. If using Git, clone the framework into a separate directory with normal authorized credentials and checkout the pinned commit. Do not copy its Git metadata. Record the SHA and confirm file contents match it. Keep the product root AGENTS.md pointing to that approved revision.
3. Copy and complete project-config.yaml and project-AGENTS.md. Set exact named repo, allowed role permissions and actual commands. Commit through the product's approved process. Templates default to disabled external writes and merge. A config file or prompt alone cannot confer GitHub privileges; configure actual least-privilege access and protections separately. Leave unavailable capabilities OFF.
4. Ask the owner to confirm or change the ten proposed maximum implementation slots, any total active-agent cap, integrated vs separate QA mode, difficulty-based implementation mapping, QA/reviewer models and cost limits. Ten is a default maximum, not a required number of running agents; it is limited by the approved configuration and actual runtime capacity. See [parallel agent policy](../rules/parallel-agents.md#models-and-concurrency). Explicit unavailable models must be held, not silently replaced. Define scope, requirements, branch names, issue/PR marker, reviewer marker, evidence storage and language. Decide whether to enable cause-neutral `verified_ci_not_executed` local fallback (OFF by default) without increasing approved costs. Existing projects must explicitly approve the new pinned revision and any expansion of prior consent; follow the [migration guidance](../rules/testing-and-ci.md#legacy-fallback-migration).
5. For first adoption or an explicitly approved migration, complete [automatic GitHub Project bootstrap](github-projects.md#automatic-project-bootstrap). Reuse the correct board and real issues where they already exist, reconcile in-flight PRs, and create only missing approved work. Bind the verified board and record any incomplete setup; keep new board-based launches off until verified. If the owner opts out, retain the explicitly approved milestone/unscoped queue instead.
6. Launch roles through the supported agent provider (Cursor, Codex, other or manual). Feed the pinned rules plus selected prompt and project config. If a provider has no worktree isolation, create separate clones/branches manually or lower concurrency. An existing PR owner retains its slot.

## Master + Worker entry points

For separate providers, paste the Master prompt from the README into the coordinator, then the Worker prompt into the coding agent. Master supplies the actual assignment and prepares supported integration after approval. Worker verifies the pinned policy and assignment before editing. Where the provider has a supported dispatch action/automation, Master may use it only after verifying the model, delivery, real run ID and capacity. Otherwise the Worker prompt is a manual handoff; no always-on behavior is implied. Do not require a custom server or ask nontechnical owners to wire multiple low-level triggers by default.

Agree the active milestone(s) or explicitly use an unscoped queue; configure priority/difficulty routing, repository-wide worker cap (default ten) and cost controls. Existing pinned projects are unchanged until their owner approves an upgrade. Old configs without dispatch fields may continue authorized existing PR maintenance but must confirm queue, difficulty model mapping, cost limits and launch capability before new dispatch under this policy.

## Session starter
Copy to your chosen orchestrator after filling the placeholders:
```text
Work only in <owner/repo>. Read AGENTS.md and .adf/project.yaml.
Load the pinned MonkeyRex revision <full SHA> and follow prompts/orchestrator.md.
Use at most the approved implementation worker count (default ten), retain active PR
owners, and prioritize existing PR feedback. Give each worker its own issue,
internal branch and isolated workspace. Dispatch only actual supported
agents/models, and verify exclusive assignment. Follow MonkeyRex evidence and
independent review gates. Do not authorize yourselves to merge or spend.
```

## QA integration
Integrated (default): master dispatches a distinct QA agent/session with [qa-engineer.md](../prompts/qa-engineer.md) and the exact-head queue if supported and authorized. Separate: owner starts QA independently with the same prompt and pinned config; orchestrator hands off tasks, waits for evidence and does not launch duplicate QA. Required tests and independent review gates are identical in both modes. A missing runtime capability is a blocker to the affected gate, not permission to skip it.

## Configure review and catch-up
Reuse an existing compatible independent reviewer where verified; otherwise create a separate independent reviewer with actual read authority and, only if granted, issue/comment/merge permissions. Reuse compatible existing listeners; configure missing supported PR/review/check event listeners with repository filter and deduplication only when authorized. Use the reviewer prompt and automation policy. Configure periodic catch-up with separate schedule, default hourly and ten-minute webhook grace, and persist decision state or reconstruct from marked comments. An event should not stop persistent listening. If platform cannot install webhook, disclose limitation and use supported scheduled/active-session polling instead.

Do not reuse an existing product's automation for another product by expanding its repo scope. Each product needs explicit authorization and separate configuration. Prefer least privilege. If independent actor identity cannot be represented safely, hold rather than self-approve.

## First integration
Validate [acceptance scenarios](acceptance-scenarios.md) in a sandbox or controlled test repo without spending extra CI. Confirm issue/PR templates, test artifact access, exact SHA checks and merge rejection on mismatched head before enabling auto-merge. Exercise the workflow on a modest independent issue, then scale workers. For future updates, review and pin a new version explicitly; never silently replace policy.
