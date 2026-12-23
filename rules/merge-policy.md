# Merge policy — fail closed

Automated merge is opt-in per named repository and authorized reviewer identity; default is OFF. Developer, QA and orchestrator cannot merge their own work. The reviewer must not submit an APPROVE as the PR author or simulate a required independent GitHub approval.

## Required preconditions (all)
- PR open, not draft, correct prefix, configured repository, internal head branch and correct target base.
- Actual current full head SHA and base SHA known, scope compliant, full diff independently reviewed by authorized reviewer (or complete reviewed baseline + verified delta).
- All actionable in-scope P0–P3 findings fixed, all required threads resolved and verified, no active changes requested or required approval missing. Required reviews, branch protections, mergeability/conflict checks, and all platform requirements satisfied.
- All necessary tests passed for that exact head; every applicable latest CI check is either SUCCESS or independently verified NOT_EXECUTED with expressly owner-enabled local fallback as in [testing](testing-and-ci.md). Neither stale CI nor local test claims qualify.
- No unmerged dependency, unresolved scope hold, stale base affecting acceptance, policy ambiguity or missing data.

## Transaction
1. Re-fetch PR, base, head, review/threads and actual CI/tests; confirm all gates. Compare latest comments/decisions to avoid duplicates. Record observed head/base and evidence.
2. Post a marked COMMENT `APPROVED FOR MERGE` (or exact fallback variant) with full head + base SHA, reviewed scope and evidence links, once for the same decision snapshot. Do not use APPROVE unless separate legitimate required approval rules explicitly authorize it and reviewer is not author; this framework uses COMMENT.
3. Immediately re-read head/base and all gates. If anything material changed, stop; invalidate stale decision and review new state. If head changed, review again. If base changed, recompute diff/risk and rerun affected tests.
4. Merge with provider's atomic expected-head SHA parameter (GitHub `expected_head_sha` or API equivalent `sha`) set to the reviewed full SHA; use merge-commit method (`merge`) unless owner-approved project rule explicitly specifies another. Never use unrestricted merge, native auto-merge, admin bypass or force. If tool cannot enforce expected SHA, do not merge. Base is rechecked immediately but cannot generally be leased by GitHub merge; use documented platform guarantees and hold where stale-base risk is material.
5. Verify provider result and re-fetch PR state; report link, reviewed head, actual merge SHA or failure. No manually closing issues, modifying repository settings or changing code to force a merge.

Leave any unresolved, unverified, conflicted, pending or platform-blocked PR open with a specific HOLD. Avoid repeatedly posting unchanged blockers.
