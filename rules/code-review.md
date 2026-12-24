# Independent review

## Review inputs and method
Read PR metadata, head/base SHA, size and file list, linked requirements and issue, complete diff, relevant code/docs, previous reviews and all paginated review threads (including outdated). Inspect actual GitHub checks/runs and required test evidence. Do not rely on claims, review phrases, or CI results for other commits.

- A new ready PR requires independent review of the current complete diff. For a new head, start from a documented independently reviewed SHA; inspect the full delta, affected call sites, changed base context, unresolved findings and acceptance. If prior review or delta cannot be established, review the entire in-scope diff.
- Focus on verifiable P0–P3 defects, regressions, contract violations, security, data correctness, visibility and lifecycle where relevant. Include missing regression/acceptance evidence as a hold when necessary. Do not demand unrelated feature completion or block on personal style.
- Post English COMMENT reviews, not identity-misrepresenting APPROVE reviews. Anchor each finding inline to a real changed line; use a summary only where inline anchoring is unavailable, with exact file/function and reason. Mark every comment you write with configured marker.
- Each finding: severity, concrete triggering scenario, expected vs actual, file/function, minimal fix direction, regression test and measurable acceptance. Clearly distinguish static inference from executed reproduction.
- Recheck exact head immediately before posting; abort/recompute if changed. Compare prior comments and threads; do not duplicate existing findings. If same root cause persists, refer to thread and new evidence rather than opening redundant threads.

## Code-first communication

- Aim for 30–60 English words per inline finding (normally at most 90, excluding code). Combine trigger and expected/actual in one sentence; use the diff anchor for location where sufficient. Preserve severity, concrete evidence, minimal fix, regression test and measurable acceptance. Exceed the target only when needed for correctness or safety.
- Prefer a minimal, context-checked replacement snippet or supported GitHub suggested change when confident it fixes the root cause. Otherwise give a precise fix direction; never guess a patch, rewrite unrelated code or apply the author's fix yourself.
- Group new findings into one COMMENT review when practical; keep its summary to the full head/base SHA, changed blockers and next action. Link existing threads instead of repeating their findings. No filler, routine praise or unchanged-status comments.
- On follow-up, verify code and new evidence, inspect affected delta and reply only to remaining/new issues. Reuse verified evidence for the same SHA and scope; ask for the specific missing evidence. Do not demand screenshots when code/test/log evidence suffices; use visual evidence only when necessary to verify visual acceptance. Do not require log-only/empty commits or redundant CI runs.
- Apply [unit-first test selection](testing-and-ci.md#unit-first-lean-integration-shared-e2e). Group findings, identify uncovered risks, and request the lowest sufficient regression layer. Reuse shared integration/E2E coverage and targeted results during iteration; reserve the full required verification for merge readiness. Avoid unnecessary evidence tooling.
- Concision is a presentation rule, never a reason to skip independent review, regression tests, required evidence, thread verification or merge gates. Use the [reviewer template](../templates/reviewer-decision.md).

## Follow-up
- Read thread replies and verify code and evidence yourself. An author may resolve a genuinely fixed thread after posting evidence, but reviewer verifies resolution and may reopen/report incorrect resolution where authorized. Outdated threads are not harmless by default.
- A reviewer must confirm all in-scope P0–P3 findings fixed and all required threads resolved; no outstanding change request or required approval may be ignored.
- For independently evidenced unrelated defects, follow [issue management](issue-management.md) and deduplicate before creating. Do not open follow-ups simply to bypass current PR findings.
- Summarize HOLD, SCOPE HOLD or merge readiness with full head SHA, base SHA, links and precisely missing gates. APPROVED FOR MERGE is a decision comment, not proof of actual CI or permission. Follow [merge policy](merge-policy.md).
