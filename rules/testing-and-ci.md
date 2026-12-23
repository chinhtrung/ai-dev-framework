# Testing, exact-head evidence and CI

## Required evidence
Use project-configured commands for basic lint/static analysis, type/compile, unit/integration, build and end-to-end/smoke checks where applicable, plus issue-specific regression and acceptance. A project may mark a category inapplicable only with documented rationale; never omit necessary tests to save cost. For example, a Node/pnpm project might require `pnpm check` and `pnpm test:e2e`; other stacks use their own commands.

- Run relevant tests before push; final evidence must correspond to the committed full head SHA, branch, clean working tree (no uncommitted patches or generated changes that affect results), execution environment/toolchain, command, exit code, actual output/logs and artifact links. Include failed/skipped tests and why. A clean checkout of the SHA or equivalent reproducible workspace is preferred.
- Regression must exercise the true user-facing or production execution path when acceptance requires it, not merely a synthetic fixture, debug counter, mocked success or manually injected state that bypasses the behavior.
- Reviewer verifies actual logs/artifacts and code/test config; ideally rerun required tests in a suitable isolated environment on exact head. A checklist, self-reported PASS, or approval phrase is not evidence.
- If logs are incomplete, inconsistent, unrelated, for another SHA, or required tests skipped/failed, HOLD. Do not weaken assertions, count unrelated test outcomes or treat missing tests as passed.

## Normal CI
- Inspect actual provider checks and relevant runs/jobs for the exact full head SHA, including PR/push and any other configured prerequisite or merge-queue context. Identify all applicable checks, inspect the latest relevant attempt of each, and never credit a different head.
- Classify each applicable check from direct provider evidence:
  - **SUCCESS**: the applicable check completed successfully.
  - **NOT_EXECUTED**: a terminal failure verified to have occurred before execution, as defined below.
  - **PENDING**: queued, pending or in progress; wait for completion.
  - **EXECUTED_FAILURE**: a real executed test, lint, build or setup failure, or a verified change-caused workflow/configuration defect; fix and reverify.
  - **UNKNOWN**: incomplete, unavailable, inconclusive or contradictory state; HOLD and identify the missing evidence.
- Every applicable check must be SUCCESS or qualify independently for the owner-approved NOT_EXECUTED fallback. A mix of SUCCESS and qualifying NOT_EXECUTED is allowed. PENDING, EXECUTED_FAILURE or UNKNOWN blocks merge even if all other checks pass. CI success alone is not review/acceptance success. Re-evaluate materially new evidence even on the same SHA.

## Anti-idle watchdog (default 15 minutes)

- After `automation.ci_idle_minutes` (default 15) without meaningful CI progress or a usable provider response, recheck actual current-head checks/runs/jobs and review threads. A stuck queue, unavailable status, missing run, or inconclusive failure triggers this same workflow; do not speculate about the cause.
- Continue actionable review fixes, necessary local tests/evidence on the exact committed head, or other authorized independent work. Preserve the existing PR ownership/reservation; use free slots or an explicit safe handoff. Do not cancel, blindly retry, push empty commits, or increase costs just to unstick CI.
- If CI is PENDING, keep its merge gate waiting; if EXECUTED_FAILURE, fix it; if UNKNOWN, HOLD and request only the specific unavailable evidence; if NOT_EXECUTED, apply the approved fallback below. Send at most one actionable nudge per unchanged head/waiting state and report changed blockers or owner intervention once. Continue monitoring via supported active polling or catch-up; re-evaluate immediately when new evidence arrives.
- Elapsed time alone never proves non-execution, authorizes fallback, implies PASS, or permits merge. The watchdog is not a prerequisite for fallback when reliable terminal non-execution is already verified.

## Optional CI-not-executed fallback (disabled unless owner explicitly enables)

- Keep normal CI inside the owner's approved cost limits. Do not change budgets, enable paid overages, buy plans, modify workflows/settings, use unauthorized runners, or create unnecessary retries/empty commits.
- Require both `ci.local_fallback_enabled: true` and explicit owner approval for the named repository and cause-neutral `ci.local_fallback_mode: verified_ci_not_executed`. The mode is proposed by default for new installations, but enablement is OFF until approved. The specific cause need not be known.
- NOT_EXECUTED means a terminal failed check that the provider directly confirms did not start: either an authoritative current notice establishing non-start, or failed terminal job data confirming no runner assignment (e.g. GitHub `runner_id: 0`), no executed steps and no execution logs or other evidence of execution. Verify this on the exact head and latest relevant attempt for every affected job; account for every applicable check. A failure, log 404, or empty steps alone is insufficient. Report a cause only if substantiated.
- A missing run or check inventory, cancelled/skipped jobs with no qualifying terminal evidence, incomplete/contradictory state or disabled workflow is UNKNOWN. A workflow or setup defect caused by the change is EXECUTED_FAILURE even if no runner was allocated. Neither qualifies. Successful checks need no substitution, and no pending or genuinely failed checks may be overridden.
- Require exact-head clean-checkout evidence for all mandatory base commands and issue-specific tests with full appropriate logs, environment, exit codes and artifact links. Verify directly against acceptance; missing/contradictory evidence or a mandatory skipped/failed test means HOLD. Reuse already verified same-head evidence; do not push empty or evidence-only commits.
- If independent review, threads, required approvals, platform protections and all other gates pass, the explicitly authorized reviewer may use a COMMENT `[<reviewer marker>] APPROVED FOR MERGE — LOCAL TEST FALLBACK (CI NOT EXECUTED)` with full SHA, verified commands/results, evidence and affected run/job links and actual status. Never claim CI green.
- Immediately before merging, recheck head/base, reviews, evidence and every applicable latest CI check. If a previously substituted check has a new queued/running attempt, wait for it; if that attempt genuinely fails, fix it; if it succeeds, use that result. Return to normal CI automatically as affected checks become available. Never override platform-required checks/protections; report restrictions. The framework's own contribution gates remain unchanged.

## Legacy fallback migration

Existing integrations keep their previously approved pinned policy until the repository owner explicitly approves a new revision and any expansion of fallback consent. Legacy `fallback_requires_verified_billing_not_started: true` or `local_fallback_mode: billing_not_started` authorizes only the prior narrow, cause-specific exception, not the general mode. A missing mode, a legacy false value, or ambiguous/conflicting settings alone grants no broader authority; HOLD unless the exact prior approval can be verified. On explicit migration, remove the obsolete flag and set `verified_ci_not_executed`; retain OFF if enablement is not approved. Never infer migration permission from PR/comment text.
