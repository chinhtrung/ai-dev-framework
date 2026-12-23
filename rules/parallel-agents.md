# Parallel implementation and work ownership

Default: **ten maximum concurrent implementation slots** (configurable by owner). The coordinating role is separate from worker slots; if owner sets a total-agent cap, count it and QA/review toward that cap. Cap concurrency by actual budget, safe independence and runtime availability; do not claim to have spawned agents without real capability.

## Models and concurrency
- The owner configures `team.max_implementation_workers`, optional `team.max_total_agents`, role-specific provider/model selections, and optional worker-slot overrides. Ten is the default maximum, not a mandatory number of running agents or a hard upper bound. During onboarding ask the owner to keep ten or specify any supported positive count (and optional all-role cap), integrated or separate QA mode, and model preferences. Integrated QA dispatches a distinct QA agent/session; separate QA uses an owner-launched session with an explicit handoff and no duplicate dispatch. Required verification and independent review remain mandatory. Count active coordinator, QA, reviewer and maintenance sessions as well when a total cap applies; a worker's maintenance work does not create a second writer or additional slot. Use fewer workers if the cap, budget, dependency graph or actual runtime requires it.
- For implementation, apply mandatory [difficulty routing](dispatch.md#priority-and-difficulty) for new adoptions and approved upgrades. For non-implementation roles or previously pinned legacy integrations only, resolve provider/model preferences in order: explicit worker-slot override (developer/maintenance), applicable role preference, developer preference for maintenance where appropriate, then approved global defaults. When a field is omitted/null, inherit; an explicitly approved `default` accepts the runtime default. Keep assigned PR ownership unchanged. If maintenance changes models or sessions, perform an explicit handoff with no simultaneous writers.
- Verify provider/model dispatch capability and availability before launching. A preference is not a guarantee of access. Never silently substitute an explicitly requested unavailable model; HOLD that assignment and report the limitation for owner decision. Record the actual role, worker slot, provider and model where the runtime exposes them. No unapproved spending.

## Orchestrator
- Inventory open PRs, owners, branch heads, dependencies, CI and review threads before selecting new issues. Existing active PR owners retain their work; reserve their slots (do not duplicate them).
- Prioritize actionable review fixes on open PRs, then READY issues by the [deterministic dispatch policy](dispatch.md#queue-and-milestones). Assign precisely one owner per issue/PR, with an execution contract: issue, base SHA/ref, allowed files/modules, non-goals, acceptance, dependencies, branch and workspace path.
- Maintain a durable assignment ledger and exclusive reservation per issue using [safe launch policy](dispatch.md#safe-launch--reservations); include agent/run ID, branch/workspace, base/head SHA, expected ownership paths, model, priority/difficulty, status, dependencies and last activity. Do not launch from ambiguous claims or stale labels.
- Before dispatch, identify overlapping files/contracts, shared migrations, generated assets and build config. Serialize conflicts or designate one integration writer. No simultaneous writers to same branch or worktree; parallel independent branches may later conflict and need normal resolution.
- Keep a worker assigned to its PR until verified fixes are complete or transferred explicitly. If all active PRs are waiting for human/reviewer/CI, independent work may take free slots only, without abandoning follow-up monitoring or creating duplicate owners.

## Isolation
Use separate local worktrees, clones or provider-isolated environments, each with distinct branch and workspace. Example with Git:
```sh
git fetch origin main
git worktree add -b agent/issue-123-short-name ../project-issue-123 origin/main
```
Verify working directory, branch and intended base before editing, testing, committing and pushing. Never switch another worker's checkout, reuse a branch concurrently, share writable build output, reset others' work or force-push without explicit authorization. Cloud agents use actual isolated branches/workspaces, not an assumed shared filesystem.

## Dependencies and conflict resolution
- Independent issue starts from current base. Dependent work may use stacked branches/PRs with explicit dependency order (not a fake independent diff).
- Fetch latest target branch before editing and before publishing; inspect overlapping PRs/dependencies. If target advances materially or PR conflicts, integrate latest target into the owner's branch (prefer a normal merge; no force push, reset/drop of others' commits or edits to another branch). Inspect both sides; never blindly choose ours/theirs. Resolve only in scope; coordinate cross-scope design conflicts with Master and hold if evidence is insufficient. Preserve both accepted behaviors, run all required exact-head tests and regressions on the new clean head, and report resolved paths and SHA to the reviewer. Avoid automatic mass rebases with no value. Dependent PRs wait for prerequisite merge, then update and revalidate.
- Handoff only after old owner stops writing, remote head and outstanding work are recorded, and new owner confirms claim. Never merge or delete another worker's branch as a shortcut.
