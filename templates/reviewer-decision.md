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

Use the actual changed-line anchor. Target 30–60 words (normally at most 90 excluding code). Include precise location if the anchor is insufficient. State whether the evidence was executed or statically inferred.

`[ADF Reviewer] [P#]` <trigger + actual vs expected>.

**Fix:** <minimal verified patch/suggested change, or precise fix direction>

**Test:** <regression + measurable pass criterion>

Example (illustrative, not a tested project patch):

> `[ADF Reviewer] [P2]` Static: `capture()` ignores a failed required command and returns success (expected nonzero).
>
> **Fix:** propagate the command's exit status after saving the transcript.
>
> **Test:** timeout returns nonzero with intact log; all-pass returns 0.

Keep the review summary to SHA, remaining blockers, evidence links and next action; do not repeat inline prose.

## APPROVED FOR MERGE (only after all gates)

`[ADF Reviewer] APPROVED FOR MERGE`

- Full reviewed head SHA:
- Base SHA:
- Independent review scope and resolved threads:
- Exact-head CI and required acceptance evidence links:
- Merge authority confirmed:

If any applicable check qualifies for verified owner-enabled local fallback, replace heading with `[ADF Reviewer] APPROVED FOR MERGE — LOCAL TEST FALLBACK (CI NOT EXECUTED)` and list each affected check/run/job, direct non-execution evidence, and complete exact-head local test evidence. Record a cause only if verified; explicitly state CI is not green.

Re-read all gates and use atomic expected-head merge, as defined in rules. Do not submit GitHub APPROVE as author.
