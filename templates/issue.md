# [P#][Agent] <one evidenced defect or logical change>

**Priority / severity:** P0/P1/P2/P3 and impact

**Difficulty:** D1 Easy / D2 Medium / D3 Hard / D4 Expert

**Difficulty reason:** one sentence based on scope, uncertainty and test complexity

**Suggested model:** approved exact display name, or tier if not yet mapped

**Milestone:** approved milestone (or explicitly approved unscoped queue)

**Expected affected paths / ownership:** files, modules, shared contracts

**Scope:** file/function/subsystem and one independent change

**Evidence:** full SHA, branch, source link(s), environment; observed vs inferred

**Reproduction:**
1. Preconditions
2. Concrete steps
3. Observed result

**Expected:** measurable behavior

**Actual:** concrete failure and impact

**Minimal fix direction:** address root cause without unrelated refactor

**Regression test:** exact scenario; how it fails before fix and passes after

**Acceptance criteria:**
- [ ] Criterion with measurable expected result
- [ ] Necessary positive/negative/lifecycle checks
- [ ] Required exact-head baseline and regression test evidence

**Non-goals:** explicitly excluded changes

**Dependency:** none or specific issue/PR links and merge order

**Dedup check:** related open/closed issues, PRs/threads checked; use existing root cause if found

**Size/independence:** feasible as one buildable/testable PR <= 3,000 changed lines.
