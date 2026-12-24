# Development lifecycle

## Intake
- Read project requirements, current architecture, relevant contracts, issue acceptance criteria and non-goals. Identify test commands, dependencies, owner and base revision. Ask or hold on material ambiguity; do not invent requirements.
- Verify issue is open, not duplicated, not already assigned to an active worker/PR, and independent of unresolved dependencies. Existing work takes priority.
- Establish a reproducible baseline. An existing independent defect is not automatically in scope; reference or triage it separately. If the present change creates a regression or violates acceptance, fix it here.

## Implementation
- Branch from current target base for independent work. Use small coherent commits and minimal changes that preserve contracts. Keep source, tests, and necessary docs in the same logical slice.
- Reproduce a defect before fixing when feasible; record pre-fix failure. Add a focused regression that fails without the fix and passes with it. For new features, verify positive, negative and lifecycle paths as applicable.
- Do not alter unrelated UI/art, product balance, infrastructure, workflows or dependencies; riskier changes need explicit scope and approval. Avoid speculative refactors and unrelated formatting.
- Use the supported dependency manager and pinned toolchain. Never hide failures by silencing errors, adding permissive fallbacks, weakening assertions, skipping tests or increasing timeouts without a root-cause justification.
- Before a push: verify branch, clean intended diff, size and dependencies; run focused tests for intermediate fixes. Before merge readiness, run all required checks on the final clean commit and publish evidence. Follow [unit-first test selection](testing-and-ci.md#unit-first-lean-integration-shared-e2e). Batch coherent fixes and avoid redundant runs, empty pushes and custom evidence runners.

## Feedback
- Re-fetch all review threads, reviews and CI. Address all applicable findings, even outdated ones. Use a verified reviewer patch when appropriate; adapt minimally if needed and explain only meaningful deviations. Reply concisely with full fix SHA, changed file/function, regression result and link to actual evidence; do not restate the finding or copy complete logs. Resolve only after verified fixes, then check resolved state.
- A reviewer remains independent and may discover further issues or reopen a thread if evidence is inadequate. Do not claim completion merely because the code was changed.
- Report blocked work honestly, preserve context, and avoid starting another change on the same branch. No direct pushes to target base, no self-approval, no merges by implementation workers.
