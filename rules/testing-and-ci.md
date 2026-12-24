# Testing, exact-head evidence and CI

## Unit-first, lean integration, shared E2E

- Cover new or changed logic and its relevant edge cases with deterministic unit tests. Reuse adequate existing coverage. For a regression, prefer the lowest layer that reproduces the actual defect. A purely visual change without new logic needs a relevant visual smoke check; capture images only when necessary for visual acceptance.
- Add integration tests when an interaction between modules, services or contracts has a risk that units do not cover. Default to one or two shared happy paths per flow. Add specific additional cases for uncovered risk (especially security, networking, persistence and concurrency) or mandatory acceptance.
- Maintain a small shared E2E suite for critical user journeys. Extend it only when lower layers cannot observe a material risk or product acceptance explicitly requires it. Do not duplicate the same assertions across layers, impose test-count/coverage quotas or expand into unrelated features.
- Run focused tests while implementing and responding to reviews. Batch coherent fixes, report targeted results on intermediate heads, and verify the configured full suite and mandatory regression/acceptance before merge readiness on the final clean head. An intermediate targeted result does not satisfy the merge gate. Reuse valid same-head evidence; verify a changed head. Required CI and product-specific tests remain mandatory.
- Use existing runners and shared test infrastructure. Publish direct logs or linked artifacts on the exact tested SHA; avoid per-PR evidence scripts, tests of unnecessary evidence tooling and log-only commits. If evidence is missing, ask for the specific gap. Never skip or weaken a mandatory test to save tokens.

Examples:
- A pure styling change: inspect the affected rendered view and reuse existing smoke coverage.
- A timed gameplay effect: unit-test timing and state transitions with a fake clock; use a shared browser flow to check actual control loss and recovery.
- A network authorization change: unit-test permission decisions and verify relevant cross-client denial or leakage paths in integration or E2E when units cannot prove the boundary.
- An intermediate fix with adequate targeted results but no full suite on that SHA: continue review; hold merge until the final clean-head requirements are met.

## Required evidence
Use project-configured commands for basic lint/static analysis, type/compile, unit/integration, build and end-to-end/smoke checks where applicable, plus issue-specific regression and acceptance. A project may mark a category inapplicable only with documented rationale; never omit necessary tests to save cost. For example, a Node/pnpm project might require `pnpm check` and `pnpm test:e2e`; other stacks use their own commands.

- Run focused relevant tests before intermediate pushes; run the configured required suite before merge readiness. Final evidence must correspond to the committed full head SHA, branch, clean working tree (no uncommitted patches or generated changes that affect results), execution environment/toolchain, command, exit code, actual output/logs and artifact links. Include failed/skipped tests and why. A clean checkout of the SHA or equivalent reproducible workspace is preferred.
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
- If CI is PENDING, keep its merge gate waiting; if EXECUTED_FAILURE, fix it; if UNKNOWN, HOLD and request only the specific unavailable evidence; if NOT_EXECUTED, apply the approved fallback below. For authorized nudges, use the [shared reminder record](automation.md#deduplicate-and-escalate) to avoid duplicate CI and worker reminders. Report changed blockers or owner intervention once. Continue monitoring via supported active polling or catch-up; re-evaluate immediately when new evidence arrives.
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
