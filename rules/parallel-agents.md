# Parallel implementation and work ownership

Default: **five concurrent implementation slots** (configurable by owner). The coordinating role is separate from worker slots; if owner sets a total-agent cap, count it and QA/review toward that cap. Cap concurrency by actual budget, safe independence and runtime availability; do not claim to have spawned agents without real capability.

## Orchestrator
- Inventory open PRs, owners, branch heads, dependencies, CI and review threads before selecting new issues. Existing active PR owners retain their work; reserve their slots (do not duplicate them).
- Prioritize actionable review fixes on open PRs, then ready issues by severity and dependency order. Assign precisely one owner per issue/PR, with an execution contract: issue, base SHA/ref, allowed files/modules, non-goals, acceptance, dependencies, branch and workspace path.
- Maintain a small durable assignment ledger (issue, agent, branch, worktree, head SHA, status, dependencies, heartbeat/last activity). Use mutually exclusive claims or one coordinator; don't assign based solely on stale labels.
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
- Refresh against latest base at appropriate points. Resolve conflicts only in the owner's branch, preserve both accepted behaviors, rerun impacted tests and publish updated full SHA. Avoid automatic mass rebases with no value.
- Handoff only after old owner stops writing, remote head and outstanding work are recorded, and new owner confirms claim. Never merge or delete another worker's branch as a shortcut.
