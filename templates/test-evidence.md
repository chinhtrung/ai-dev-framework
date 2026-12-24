# Test evidence — exact-head record

- Repository / PR / issue:
- Full HEAD SHA:
- Branch:
- Base SHA used for scope:
- Test start/end (UTC):
- Clean status at test start: output of `git status --porcelain` (empty expected); include command and output. If generated files appear later, explain and verify no tested-source changes.
- `git rev-parse HEAD` output:
- Worktree/checkout isolation:
- OS / architecture / runtime / dependency manager / browser / container versions:
- Install/build prerequisites, lockfile, test config and environment relevant to outcome (no secrets):

| Command (exact) | Exit code | Passed / failed / skipped | Result | Full log or artifact link |
| --- | --- | --- | --- | --- |
| <required base command> | <code> | <counts> | PASS/FAIL/UNVERIFIED | <link> |
| <required E2E command> | <code> | <counts> | PASS/FAIL/UNVERIFIED | <link> |
| <issue regression/acceptance command> | <code> | <counts> | PASS/FAIL/UNVERIFIED | <link> |

## Regression / acceptance
- Pre-fix reproduction or negative witness:
- Exact code/test path and assertion:
- Positive, negative, edge/lifecycle and production path evidence as applicable:
- Criterion-by-criterion conclusion and links:

## CI
- Exact-head PR/push run links and actual status/conclusion:
- Relevant job logs:
- If local fallback is enabled: approved mode, each applicable latest job's classification and direct current evidence of non-execution (runner assignment, steps, terminal status, logs or an authoritative provider notice), actual run status, and all replacement local command outputs. Record a cause only when verified; never label CI green when fallback is used.
- Failed/skipped/unrun/mismatched checks and reason:
- Limitations and remaining unverified criteria:

During iteration, provide focused results and identify any mandatory checks still pending. Before merge readiness, complete this record for the final clean head. Reuse existing runners and do not create per-PR evidence tooling. Attach complete appropriate logs via approved private artifact storage or an approved stable comment/artifact reference. Link that exact-head record from each relevant review thread instead of duplicating it; never commit a self-referential log just to document the already-tested head. Summary alone is not evidence. Reviewer must verify independently.
