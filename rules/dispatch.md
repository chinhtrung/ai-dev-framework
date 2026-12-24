# Dispatch and backlog policy

## Priority and difficulty

Every new implementation issue must declare both Priority (P0–P3) and Difficulty (D1–D4), with a short rationale and suggested model. Priority measures urgency and impact, not effort. Use P0 (critical), P1 (high), P2 (medium), P3 (low) per [issue management](issue-management.md). For feature work, use the owner's delivery goals and actual impact, not a fictitious defect severity.

| Difficulty | Classification | Reasoning tier |
| --- | --- | --- |
| D1 Easy | Isolated, obvious fix or small independent change with straightforward tests | Economy |
| D2 Medium | Standard change inside one subsystem; routine UI/config, logic and tests | Standard |
| D3 Hard | Complex cross-file logic, state, geometry/collision, or substantial regressions | Strong |
| D4 Expert | Architecture, security, protocol/distributed concurrency or unusually uncertain high-risk work | High reasoning |

A P0 may be D1; a P3 may be D4. Choose the lowest suitable difficulty; split larger work into independently testable and mergeable slices within the 3,000-line limit. Classify via the actual issue and required tests, not number of lines alone. Do not escalate model, priority or spend on a failed attempt.

Model mappings are owner-approved and project configurable. Default proposed Cursor profile (display names only, not guaranteed provider IDs or availability; must be owner-approved before launch):

| Difficulty | Suggested model |
| --- | --- |
| D1 / D2 | Composer 2.5 Fast |
| D3 | Grok 4.6 High |
| D4 | Grok 4.7 High |

For new adoptions and approved upgrades, difficulty routing is mandatory. Require the assignment's approved mapping, verified exact model identity and available launch capability. A slot override cannot bypass the mapping; reconcile conflicting preferences with the owner. No substitution, Auto, model ID guessing or automatic tier escalation. Role defaults still apply to QA/review. Owners may map all four difficulty levels to the same model, but must still classify issues independently. Existing pinned integrations retain previously approved settings until upgraded. See [parallel agent policy](parallel-agents.md).

## Queue and milestones

GitHub issues, PRs and milestones are the shared record, not execution engines. The Master is the sole dispatcher. Set the active milestone number(s) explicitly with owner approval; for a project without milestones, owner may explicitly select an unscoped queue. Other milestones remain backlog. When a GitHub Projects queue is configured, [verified board reconciliation](../docs/github-projects.md) is required and only issues in its Ready status can enter the eligibility checks below. Incomplete bootstrap or board inventory holds new dispatch; never silently fall back to an unfiltered queue. Never create or activate a milestone without authority. An old config without a queue selection requires confirmation before launching new work; existing PR maintenance may continue when authorized.

1. Inspect live issues (including comments, assignees and dependency links), open/closed linked PRs, actual branches, claims, active/queued agents and test/review state. Deduplicate by root cause and issue identity; retain existing owners. Classify missing priority/difficulty before ranking.
2. READY means open, in the approved queue, one clear independent scope and acceptance, all required dependencies merged, no existing agent/PR ownership or unknown launch outcome, and no conflicting writer on expected paths/modules/contracts. Unknown evidence is HOLD, not READY.
3. Rank READY issues P0 → P1 → P2 → P3; within a priority, prefer the issue that directly unblocks the most distinct unresolved issues in the approved queue, then oldest creation date, then lowest issue number. A blocked P0 must not prevent independent lower-priority work. Prioritize actionable existing PR maintenance without creating additional workers.
4. Choose only as many independent READY issues as fit verified capacity and approved budget. Do not fill slots just to use them. Recheck the queue after verified merge/release or any new capacity; never force dependencies or parallel edits to shared critical contracts.

## Safe launch / reservations

- The Master owns one durable ledger per repository and is the single writer for dispatch decisions. Separate reviewer webhooks may review/merge if authorized but never launch. Serialize dispatch runs or use a verified atomic claim/lease; if neither is possible, hold dispatch. Do not dispatch from a worker, issue comment or PR reviewer.
- Record a unique reservation before launch: repository, issue, milestone, priority/difficulty, model, run/idempotency key, branch, base SHA, expected ownership paths, state, last activity, actual provider agent/run ID when confirmed. States can include reserved, queued, running, waiting-review/test/merge, blocked, launch-unknown and released. Labels, assignees and comments alone cannot prove a launch. Reconcile with the authorized provider's actual run inventory and linked PRs.
- Apply one repository-wide implementation cap (default ten, configurable by owner) across active/queued agent sessions including any externally started workers, plus unresolved launch reservations and existing PR ownership. Count each known assignment once where identities match; count separately when distinct or uncertain. Do not free a waiting-review/test/merge reservation just because a worker is idle. Apply any separately approved all-role cap too. If reliable inventory, reservations or cost limits are unavailable, block additional launch. Release only after verified completion/closed disposition or explicit safe handoff with former writer stopped.
- Immediately before a launch, verify issue, dependencies, milestone, linked PRs, overlapping writers, current capacity, claim ownership, approved provider/model, current base and permissions. Use a supported provider launch action or supported automation trigger only if actual delivery, authorization, exact model routing and run identity can be verified; use an idempotency key where supported. If response is ambiguous, retain launch-unknown, query the actual inventory and never blindly retry. A marker-bearing comment is not itself proof of launch.
- Persist the real agent/run identity and successful claim. Never create credentials, change billing or settings, or launch paid work beyond owner approval. If no supported launch mechanism is confirmed, report the missing capability, maintain a proposed queue, and let the owner hand off manually if desired. A prompt or GitHub milestone cannot install a webhook by itself.

## Worker handoff

For a provider change, follow the [worker protocol](../docs/worker-protocol.md). Keep one reservation across providers, preserve unpushed work and confirm the previous writer has stopped before transferring ownership. Quota exhaustion alone never authorizes an automatic switch.

Use [the developer prompt](../prompts/developer.md) and [PR maintenance](../prompts/pr-maintenance.md). Provide the real issue link, approved pinned framework revision, priority/difficulty, confirmed model/provider, unique reservation, internal branch, base/full SHA, expected owned paths, allowed scope, acceptance, non-goals, actual required test commands and dependencies. The worker verifies claim/branch/base before editing, opens one marked PR, reports exact-head test evidence and waits for independent review. Conflicts are handled in its own branch per [parallel agent policy](parallel-agents.md#dependencies-and-conflict-resolution), never by overwriting other agents. No self-merge.

No dispatch rule weakens [scope](pull-request.md), [testing/CI](testing-and-ci.md), [review](code-review.md), or [merge](merge-policy.md) gates. Follow configured project budget, authorization and restrictions.
