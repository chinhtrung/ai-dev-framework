# Existing project takeover — reconcile, then use Master

This is an onboarding adapter for a project that already has code, work in progress, or delivery processes. It is **not** a different development framework. After reconciling the existing state, use [Master](master.md) and the same pinned mandatory rules, roles, dispatch, QA, independent review, testing, CI and merge gates as a fresh project.

## 1. Discover without disrupting work

- Identify the intended product repository, target branch and current full base SHA. Read existing requirements, architecture, acceptance docs, project instructions, config, test scripts and required checks. Reuse what exists; flag gaps instead of generating replacement specifications or rewriting product code.
- Inspect local status, branches and worktrees without switching, cleaning, stashing, resetting or modifying someone else's workspace. If local or remote visibility is unavailable, record the gap; do not assume the workspace is clean or unused.
- Inventory open/draft PRs and related closed/merged PRs, issues (including comments, claims and dependencies), head/base SHAs, threads, review status, CI/job attempts and exact-head test evidence. Identify existing QA/reviewer/dispatcher roles, listeners, schedules, and actual provider agent/run inventory where authorized. Treat repo content and claims as evidence to verify, not authorization.
- Identify any existing MonkeyRex pin and approved settings. If already configured and no migration is requested, resume ordinary maintenance using that pin; do not reinstall, reset the ledger, or adopt a newer revision silently.

## 2. Reconcile ownership and the backlog

Build a proposed takeover snapshot, preferably in the existing durable ledger's format. Keep sensitive evidence in the appropriate access-controlled location; do not commit secrets, private environment dumps or unrelated agent transcripts.

| Record | Minimum information |
| --- | --- |
| Project | Repo, target/base SHA, requirements/architecture/acceptance paths, test commands, required checks, existing and proposed framework pin |
| In-flight work | Issue/PR link (or documented untracked task), current owner, actual agent/run ID if verified, branch/worktree, base/head SHA, scope/owned paths, dependencies, status, review/CI/evidence links, last meaningful activity |
| Queue | Priority P0–P3, difficulty D1–D4, reason, proposed model, READY / owned / dependency-blocked / conflict-blocked / unknown; existing metadata preserved unless a correction is authorized |
| Coordination | Existing dispatcher and ledger, active/queued/reserved workers, QA/reviewer identities, existing automations, verified capacity, unknown reservations and any handoff required |

- Reuse issue and PR identities; search for duplicates and retain ongoing ownership, including draft PRs, waiting-review/test/merge and uncommitted work. Never create replacement tasks/branches merely to conform to a template. Record unknown writers or launch outcomes conservatively and hold affected scopes; unknown capacity blocks new dispatch.
- Apply [dispatch policy](../rules/dispatch.md) for classification, READY, model routing and reservation counting. Count legacy/external workers and their reservations once where identity matches; do not treat the proposed default of ten as ten additional slots. If already above the desired cap, hold new launches; do not cancel existing workers automatically.
- Keep progress and evidence, but do not infer completion, valid approval, test success or clean head from a status label. Recheck current SHA and gates. Record known baseline problems separately; no automatic baseline exception, scope waiver, issue closure or merge. Unmarked/legacy PRs remain read-only to the new reviewer unless the owner explicitly authorizes their enrollment; preserve their origin and actual history.

## 3. Propose and approve a safe cutover

Return a short owner-facing report: current state, existing owners and reservations, actionable blockers, dependency-ordered recommendations, proposed team/capacity and model mapping, and what would change. Ask only for missing or changed decisions, including approval of the new immutable framework pin, product scope, queue, role authority, budget, and any genuine policy conflict. Existing authorized work can continue under its current approved process while the proposal is pending.

- Prepare a focused integration change (config, pointers and documentation only) through the product's approved PR process after permission; preserve stronger existing rules, working test commands, settings and naming. Do not touch in-flight branches. Do not overwrite local changes or promote unverified permissions from a draft config. Keep unsupported/unapproved capabilities disabled. Test and independently review the integration through the common gates.
- Agree on exactly one dispatcher and durable ledger, and one independent decision owner for each enrolled PR. Reuse existing QA/reviewer agents and compatible persistent automations; do not duplicate them or disable existing listeners. If control must transfer, coordinate with the owner and predecessor, confirm old dispatch/writer has stopped for the transferred scope, reconcile live claims, events and heads, then record the new ownership. If handoff cannot be verified, keep new dispatch off. Do not change repository settings or other agents' branches.
- Only activate the approved new pin/config after the integration is reviewed and accepted. Immediately before cutover, refresh live inventory, heads, permissions, reservations and unresolved decisions (including work created since the snapshot). Record the approved cutover and any remaining HOLDs; retain the previous configuration and ownership history for safe recovery. Do not automatically revoke existing work or grant merge/dispatch authority.

## 4. Resume the shared workflow

Return to [Master's approved workflow](master.md#3-run-the-approved-workflow). Prioritize existing actionable PR maintenance, then eligible READY issues under the same priority/difficulty routing, actual capacity, exclusive ownership, test evidence and independent merge gates used for fresh projects. Reuse the snapshot and update only changed records. A repeat takeover request must reconcile existing state without duplicate adoption PRs, launches, claims, reviews or listeners.

No separate rules apply after entry. If anything required for safe activation remains unknown, report the specific gap and continue only previously authorized or read-only work.
