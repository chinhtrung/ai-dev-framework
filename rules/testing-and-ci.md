# Testing, exact-head evidence and CI quota

## Required evidence
Use project-configured commands for basic lint/static analysis, type/compile, unit/integration, build and end-to-end/smoke checks where applicable, plus issue-specific regression and acceptance. A project may mark a category inapplicable only with documented rationale; never omit necessary tests to save quota. For example, a Node/pnpm project might require `pnpm check` and `pnpm test:e2e`; other stacks use their own commands.

- Run relevant tests before push; final evidence must correspond to the committed full head SHA, branch, clean working tree (no uncommitted patches or generated changes that affect results), execution environment/toolchain, command, exit code, actual output/logs and artifact links. Include failed/skipped tests and why. A clean checkout of the SHA or equivalent reproducible workspace is preferred.
- Regression must exercise the true user-facing or production execution path when acceptance requires it, not merely a synthetic fixture, debug counter, mocked success or manually injected state that bypasses the behavior.
- Reviewer verifies actual logs/artifacts and code/test config; ideally rerun required tests in a suitable isolated environment on exact head. A checklist, self-reported PASS, or approval phrase is not evidence.
- If logs are incomplete, inconsistent, unrelated, for another SHA, or required tests skipped/failed, HOLD. Do not weaken assertions, count unrelated test outcomes or treat missing tests as passed.

## Normal CI
- Inspect GitHub checks and relevant pull_request and push workflow runs for exact full head, job conclusions and logs; identify required and applicable checks from project policy and platform, including any required merge queue/check context. Inspect latest relevant attempts, do not conflate previous heads or stale successful runs.
- While any relevant job is queued/pending/in progress, wait. Genuine build, lint, test, or other CI failures must be fixed and reverified; local success cannot erase them. Unknown failures or missing CI without verified exception mean HOLD.
- CI success alone is not review/acceptance success. If evidence arrives for the same head, re-evaluate. If a run completes for an older SHA, do not credit current head.

## Anti-idle watchdog (default 15 minutes)

- While an assigned PR is waiting for CI with no job start or meaningful status progress for `automation.ci_idle_minutes` (default 15), recheck actual runs/checks and review threads once. If billing was previously confirmed and the same no-start pattern persists, treat it as **suspected billing** for scheduling work only, not as verified CI failure evidence.
- Do not wait idly: continue actionable review fixes, required local tests/evidence on the exact current head, or other independent authorized work. If CI is actually pending/running, leave its merge gate waiting; if it genuinely failed, fix it. Do not cancel, retry, push empty commits, or spend more to unstick CI.
- Timeout alone never enables fallback, implies PASS, or permits merge. Only the verified billing/no-start evidence and owner approval below can enable fallback. If still unverified, retain a CI HOLD and request only missing proof; report changed state once. Keep the PR owner and monitoring; use free slots or an explicit safe handoff for independent work.

## Optional quota/billing fallback (disabled unless owner explicitly enables)
- Keep normal CI within the owner's approved free/included allowance. Do not change budgets, enable paid overages, buy plans, modify workflows/settings, use paid runners or create unnecessary retries/empty commits.
- Fallback applies ONLY when reliable current evidence shows the relevant CI jobs **did not start** because of quota/billing/payment/spending-limit restrictions. A failure with no logs/steps is not, on its own, definitive proof. Check actual runs and authoritative provider warning for current blocker; prior billing evidence may corroborate, not permanently exempt unrelated runs.
- Require exact-head clean-checkout evidence for all mandatory base commands and issue-specific tests with full appropriate logs, environment, exit codes and artifact links. Verify directly and compare with acceptance. If applicable CI is genuinely running or failed its tests, wait/fix, not fallback. Missing/contradictory evidence or any mandatory skipped/failed test => HOLD.
- If independent review, threads, required approvals, platform protections and every other gate pass, an explicitly authorized reviewer may use a COMMENT `[<reviewer marker>] APPROVED FOR MERGE — LOCAL TEST FALLBACK (CI QUOTA/BILLING BLOCKED)`, full SHA, verified commands/results, links, and actual unavailable run status. Never claim CI green.
- Return automatically to normal CI when available. Immediately before merging recheck actual CI, head/base, reviews and evidence. Do not bypass required checks/branch protection if platform disallows merge; report blocker.
