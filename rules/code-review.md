# Independent review

## Review inputs and method
Read PR metadata, head/base SHA, size and file list, linked requirements and issue, complete diff, relevant code/docs, previous reviews and all paginated review threads (including outdated). Inspect actual GitHub checks/runs and required test evidence. Do not rely on claims, review phrases, or CI results for other commits.

- A new ready PR requires independent review of the current complete diff. For a new head, start from a documented independently reviewed SHA; inspect the full delta, affected call sites, changed base context, unresolved findings and acceptance. If prior review or delta cannot be established, review the entire in-scope diff.
- Focus on verifiable P0–P3 defects, regressions, contract violations, security, data correctness, visibility and lifecycle where relevant. Include missing regression/acceptance evidence as a hold when necessary. Do not demand unrelated feature completion or block on personal style.
- Post English COMMENT reviews, not identity-misrepresenting APPROVE reviews. Anchor each finding inline to a real changed line; use a summary only where inline anchoring is unavailable, with exact file/function and reason. Mark every comment you write with configured marker.
- Each finding: severity, concrete triggering scenario, expected vs actual, file/function, minimal fix direction, regression test and measurable acceptance. Clearly distinguish static inference from executed reproduction.
- Recheck exact head immediately before posting; abort/recompute if changed. Compare prior comments and threads; do not duplicate existing findings. If same root cause persists, refer to thread and new evidence rather than opening redundant threads.

## Follow-up
- Read thread replies and verify code and evidence yourself. An author may resolve a genuinely fixed thread after posting evidence, but reviewer verifies resolution and may reopen/report incorrect resolution where authorized. Outdated threads are not harmless by default.
- A reviewer must confirm all in-scope P0–P3 findings fixed and all required threads resolved; no outstanding change request or required approval may be ignored.
- For independently evidenced unrelated defects, follow [issue management](issue-management.md) and deduplicate before creating. Do not open follow-ups simply to bypass current PR findings.
- Summarize HOLD, SCOPE HOLD or merge readiness with full head SHA, base SHA, links and precisely missing gates. APPROVED FOR MERGE is a decision comment, not proof of actual CI or permission. Follow [merge policy](merge-policy.md).
