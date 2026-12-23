# Issue management

## Triage and evidence
1. Confirm the behavior from a reproducible scenario, authoritative code/docs, logs or an owner-supplied observation that can be validated. Record full source SHA/branch when available and distinguish observed facts from hypotheses.
2. Search open/closed issues, PRs and relevant threads for the same root cause; reuse/link existing work. Do not create a new issue just to repeat an in-scope review comment.
3. Classify severity by impact, not by how hard it is to fix:
   - **P0**: critical outage, catastrophic data/security loss or release-stopping failure with immediate broad impact.
   - **P1**: serious correctness, security or core-flow failure, major regression or acceptance evidence that can falsely pass.
   - **P2**: meaningful scoped defect or usability problem, including recoverable broken behavior.
   - **P3**: lower-impact actionable defect with evidence; not a stylistic preference.
4. Classify difficulty independently from severity using [dispatch policy](dispatch.md#priority-and-difficulty). Record Difficulty (D1–D4), a one-sentence rationale and the suggested approved model (or an unmapped tier if no model is approved). Do not change severity to obtain a stronger model. Reassess older issues from evidence; change only metadata with authority and a fresh read, never acceptance silently.
5. Each issue is one evidenced defect or one justified independent logical change. Use configured naming convention (default `[P#][Agent] Summary`), English technical content and measurable acceptance criteria. See [issue template](../templates/issue.md).

## Scope and dependencies
- Each issue/slice must reasonably fit a single independent PR at or below 3,000 changed lines. Split larger work by cohesive buildable dependency boundaries; record prerequisite issue/PR links and merge order. Never create speculative backlog or omnibus subsystem audits.
- Define explicit non-goals and ownership; do not bundle unrelated fixes. If an independently evidenced issue falls outside a PR, file a follow-up only after deduplication. Block the current PR only when its own diff causes a regression or fails acceptance.
- The orchestrator tracks ownership and status; one worker claims each issue. Existing implementation and open PRs must be checked before assigning new work.
- Link the issue from the PR using the project's convention. Closing behavior follows owner policy and platform rules; reviewer must not manually close issues merely on review or merge.
