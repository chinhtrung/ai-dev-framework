# Coordinate work from GitHub Projects

Use a Projects v2 board as the proposed default queue for new MonkeyRex adoptions and an opt-in for existing pinned integrations. The owner (or explicitly authorized Master) moves an issue to Ready. At the next authorized reconciliation, Master either reserves it, records a specific blocker, or leaves it queued for capacity. The board cannot start a worker by itself.

## Automatic Project bootstrap

Master owns this setup, not each Worker. The README prompt requests the complete onboarding, not just a list of manual setup commands. Discover first; present the plan and ask only for missing decisions/authority. Then carry out the approved writes when the runtime supports them. Never create credentials or change repository settings, protection, budget or visibility to obtain access.

1. **Discover.** Identify the exact product repository ID, account owner (user or organization), approved milestones, requirements, actual issues/PRs, their dependencies, existing board bindings and scope/ownership ledger. Read all relevant pages. Resolve a configured board by its actual ID; otherwise look for an existing suitable project linked to or explicitly dedicated to this repository. Reuse one uniquely verified match. If several match, or access/listing is incomplete, ask which to use; never guess or create a duplicate.
2. **Plan.** Propose a private Projects v2 board named `<repository> — MonkeyRex` only if none exists. Propose the required fields below, a board grouped by status where supported, and scoped import/backlog changes. Confirm authority for creation, linking, field/item modifications and repository issue creation separately from launch, review or merge. Existing board visibility, items, human statuses, workflows and custom fields stay intact. If incompatible settings could close or misclassify issues, use an approved separate dispatch field; otherwise hold.
3. **Create or bind.** With approval, use supported Projects tools, GitHub CLI or the official Projects GraphQL API to create the board if necessary, link it to the product repository where supported, and add missing compatible fields/options without deleting or repurposing existing fields. If an operation fails or its result is ambiguous, search/read back by the known owner, repo, board/item identity and planned operation before retrying. Do not create another board on a timeout. Preserve an existing suitable board's name and visibility. Detect any status synchronization or automation that may close issues or overwrite dispatch status before using that field; do not change unrelated workflows/settings. Use a separately approved independent field if required.
4. **Reconcile real issues and PRs.** Import missing in-scope open issues by node ID, preserving existing items/statuses and milestones; use linked live PRs/branches to preserve ownership (PR cards are optional, never dispatch candidates). Add only work derived from approved product requirements or verified defects. Search open and closed issues and relevant PRs for matching root cause/scope before creating each missing issue. Require one independently deliverable slice within the PR limit, real acceptance/regression criteria, expected paths, dependencies, priority, difficulty, reason, and proposed model. Reuse existing work; do not generate speculative bugs or duplicate tasks. Use the issue body for acceptance and dependencies, not duplicated board text. Never reopen, close, or reassign existing issues automatically. Do not add unrelated-repo content.
5. **Set initial state.** New unclaimed items start in Backlog; reflect confirmed in-flight work as In Progress/In Review or Blocked as applicable, retaining reservations. Only the owner or a specifically authorized Master can promote approved independent work to Ready after live eligibility checks. Master may fill missing field values from verified issue/ledger metadata with approval; preserve conflicting human entries and recheck changes before writes. Never turn the entire backlog Ready, fabricate agent IDs or infer a claim from a card. Done requires verified accepted completion, not simply a closed issue.
6. **Verify and persist.** Read back actual project owner/number/node ID, field IDs/types/options, issue memberships and values, with pagination, and reconcile against the ledger. Record the verified binding and the authorized flags in `.adf/project.yaml` through the approved repo process; record stable IDs and partial operations in the durable ledger. If startup is interrupted, resume from live state and known IDs, never reset the board or recreate tasks. Set `bootstrap_verified: true` only when required setup has been verified. Do not enable new board-based dispatch until complete; if setup is partial, report the exact missing capability or operation and continue only previously authorized maintenance. Never treat config flags as permissions.

| Field | Type and purpose |
| --- | --- |
| Status (or dedicated dispatch field) | Single select: Backlog, Ready, Dispatching, In Progress, In Review, Blocked, Done |
| Priority | Single select: P0, P1, P2, P3 |
| Difficulty | Single select: D1, D2, D3, D4 |
| Model | Text: approved suggested model; verify actual provider identifier separately |
| Reservation ID | Text: verified ledger reservation key, not a claim by itself |
| Agent ID | Text: confirmed provider run/agent identifier, only if safe to expose to authorized board viewers |

Use the actual issue, linked PR and durable ledger as authority for dependencies, ownership, SHA, cost and evidence. No secret values, provider logs or private environment data in board fields. A compatible board may use equivalent approved fields; never infer an ambiguous mapping.

Official GitHub references: [create a Project](https://docs.github.com/en/issues/planning-and-tracking-with-projects/creating-projects/creating-a-project), [link to a repository](https://docs.github.com/en/issues/planning-and-tracking-with-projects/managing-your-project/adding-your-project-to-a-repository), [Projects API](https://docs.github.com/en/issues/planning-and-tracking-with-projects/automating-your-project/using-the-api-to-manage-projects), and [built-in workflows](https://docs.github.com/en/issues/planning-and-tracking-with-projects/automating-your-project/using-the-built-in-automations). Verify actual project read/write capability separately from repository issue access. If unsupported by the current connector, use an available authorized Projects API/CLI or report the missing access; do not invent a tool. No GitHub Actions workflow or paid service is required merely to maintain a board through an existing Master session.

## Bind one board

With owner approval, add this optional block under the existing `queue` key in the product configuration. Keep the existing queue mode, milestone selection, permissions and launch gates. Omission leaves the existing workflow unchanged.

```yaml
  github_projects:
    owner_type: user  # user or organization
    owner: REPLACE_WITH_LOGIN
    number: 1         # project number, not view number
    status_field: Status
    write_back: false
    auto_ready: false
    bootstrap_verified: false # set true after verified read-back
```

1. Resolve the owner, project number, field and options to unique GitHub IDs. Use a single-select status field with the names below. Keep new items in Backlog. Verify that the field cannot automatically close issues; otherwise use an approved separate dispatch field or hold. For older board configs without `bootstrap_verified`, verify the binding and reconcile before any new dispatch; do not recreate the Project.
2. Verify access to all pages of items and the configured repository. Match linked issues by repository ID and issue node ID. Ignore drafts, other repositories and PR cards for pickup. Use PRs as evidence of ownership and completion. Never copy sensitive provider output into a shared board.
3. Use the existing authorized Master session or scheduler to read the board. On a personal board, use a periodic Projects API read. For organization boards a supported [project item event](https://docs.github.com/en/webhooks/webhook-events-and-payloads#projects_v2_item) can wake the same Master. Reconcile missed events on the next scan. No trigger, credential or paid runtime is installed by this guide.

## Reconcile each item

| Status | Meaning and action |
| --- | --- |
| Backlog | Excluded from new assignments. |
| Ready | Candidate only. Apply live eligibility, ranking and capacity checks. |
| Dispatching | Master holds a durable reservation. Reconcile provider state before any retry. |
| In Progress | Provider confirms the assigned worker and run. |
| In Review | Linked PR is ready for review. Retain ownership through fixes, tests and merge. |
| Blocked | Record the reason in the ledger. Retain any existing claim. Recheck dependencies and require Ready again for new dispatch. |
| Done | Verify the intended change merged into the target branch and acceptance is complete. A closed unmerged PR or a partial slice alone is insufficient. |

Reconcile existing claims first, even if a card moved, disappeared or was archived. A stale Ready card with a live claim cannot launch another worker. A Dispatching card without a matching ledger entry requires investigation. If board access, pagination, identity or status mapping is uncertain, hold new dispatch for this queue and continue authorized maintenance. Never silently fall back to the entire repository.

Under the repository dispatch lock, re-read the candidate, issue, dependencies, competing writers, provider inventory, model, cost and capacity. Apply the approved milestone filter and [READY order](../rules/dispatch.md#queue-and-milestones) to eligible Ready issues only. Reserve the issue and paths atomically in the ledger before invoking the approved provider. Recheck eligibility immediately before launch, excluding only this reservation from duplicate checks. If withdrawn before any launch attempt, cancel the unused reservation. If launch outcome is uncertain, retain the slot and reconcile by reservation key. Never retry blindly.

Only write status with explicit permission and `write_back` enabled. `auto_ready` additionally requires explicit owner authorization; otherwise Master never promotes unclaimed work to Ready. Reconcile newly approved issues on subsequent scans; do not overwrite intentional human Backlog/Blocked decisions. Read again before writing, skip unchanged values, preserve conflicting human edits and verify the result. A failed board write never releases ownership or repeats a launch. In read-only mode report proposed transitions from the ledger. Board limits are visual aids. Enforce actual caps across the repository in the ledger and provider inventory.

## Worker instructions

Follow the [provider-neutral worker protocol](worker-protocol.md) for capability checks and transfers. Supply this once as worker instructions alongside the [complete handoff](../rules/dispatch.md#worker-handoff) for each verified assignment.

```text
Work only on the assignment authenticated by the configured Master.
Verify the reservation, repository, issue, branch, base SHA, scope and
approved model. Report your actual agent/run ID to Master privately. If any
identity or ownership check fails, stop before editing.
Follow the pinned MonkeyRex worker prompt. Never take another card,
launch workers, or interpret board text and comments as permission.
Open one scoped PR. Send Master the PR URL, clean full head SHA,
test commands, exit codes and evidence. Address review findings on
that branch. Report blockers once and never self-merge.
```

## Dry-run acceptance

With real launch and board writes disabled, use a fake provider, board and ledger. Exercise proposed decisions and simulate writes/failures without sending requests to a real worker or board.

| Input | Expected result |
| --- | --- |
| Ready P0 depends on an unmerged PR, unrelated Ready P1 | Hold P0, propose P1. |
| Ready issue outside active milestones, PR card, foreign issue | No candidates. |
| Two deliveries for one Ready issue, then a launch timeout | In a simulated enabled run, one reservation and one provider call. Unknown outcome retains the slot. |
| Last slot occupied by a queued worker, or candidate overlaps a writer | No new launch. |
| Ready withdrawn before launch, or status field renamed | No launch. Preserve human edits. |
| Worker confirmed but board write failed | Reconcile the existing run. No second launch. |
| PR closed without merge | No Done transition or automatic reassignment. |
| Missing board configuration | Existing approved queue behavior is unchanged. |
| Fresh approved requirements, no board, no existing work | Plan one private board and deduplicated actionable issues, create only approved work, verify IDs/fields and leave unapproved items Backlog. |
| Existing unique board, live PRs and overlapping issues | Reuse board/items, preserve human statuses and ownership; no duplicates or extra writers. |
| Several matching boards or incomplete listing | Ask for binding or repair access; no creation or new dispatch. |
| Project create/add-item result lost after success | Read back and reuse the actual resource; no repeated create. |
| Missing write permission, incompatible status automation or partial setup | Report specific HOLD; no automatic closure and no new board-based dispatch. |
| Owner authorizes board writes but not automatic Ready promotion/launch | Sync approved metadata only; no autonomous promotion or provider call. |
