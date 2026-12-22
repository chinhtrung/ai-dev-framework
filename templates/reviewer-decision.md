# Reviewer decision COMMENT (English)

Every posted comment uses the configured marker, e.g. `[ADF Reviewer]`. Replace placeholders; avoid duplicate decisions for unchanged evidence.

## HOLD / SCOPE HOLD

`[ADF Reviewer] HOLD` or `[ADF Reviewer] SCOPE HOLD`

- PR / full head / base SHA:
- Size / file count / linked issue / dependencies:
- Verified findings or unchanged thread links (do not repeat inline findings):
- Actual CI/run state and missing evidence:
- Required next action:

## Inline finding

`[ADF Reviewer] [P#]` <concise root cause>

- Repro/trigger (observed or statically derived):
- Expected vs actual:
- File/function and relevant changed line:
- Minimal fix:
- Regression test:
- Acceptance criterion:

## APPROVED FOR MERGE (only after all gates)

`[ADF Reviewer] APPROVED FOR MERGE`

- Full reviewed head SHA:
- Base SHA:
- Independent review scope and resolved threads:
- Exact-head CI and required acceptance evidence links:
- Merge authority confirmed:

For verified owner-enabled quota fallback, replace heading with `[ADF Reviewer] APPROVED FOR MERGE — LOCAL TEST FALLBACK (CI QUOTA/BILLING BLOCKED)` and list exact-head local test evidence, actual unavailable runs and direct current billing-block confirmation; explicitly state CI is not green.

Re-read all gates and use atomic expected-head merge, as defined in rules. Do not submit GitHub APPROVE as author.
