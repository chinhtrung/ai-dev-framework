# Worker protocol

Use the same GitHub issue and pull request throughout an assignment, even if the coding tool changes. Master coordinates the work. Workers implement one assigned change. The independent reviewer retains review and merge decisions.

## Check the environment

For each approved provider, verify these capabilities in the current environment. Report the result during onboarding and when it changes. A provider name in a prompt proves none of them.

| Check | What Master must establish |
| --- | --- |
| Repository access | The worker can read the issue and pinned rules, work on the assigned internal branch, run the required tests and return evidence. |
| Delivery | Identify the actual launch action or the person starting a manual session. Verify the selected model against the approved difficulty mapping and cost limits. |
| Ownership | Identify the active and queued workers across all providers, the exclusive reservation and a way to confirm the old writer has stopped. |
| Confirmation | Verify the actual session or run identity, repository, branch and model through the authorized runtime. Reconcile an unknown launch before retrying. |

Use automatic pickup only when the approved dispatcher can verify all applicable [dispatch gates](../rules/dispatch.md) and launch is enabled. If only automatic delivery is missing, prepare the same assignment for an authorized manual start. Hold edits until ownership and identity are verified. If the board is unavailable, follow the [queue rules](github-projects.md#reconcile-each-item). A Ready card alone never starts or authorizes a worker.

## Leave a portable record

Use the issue for scope, dependencies, acceptance and non-goals. Use the PR for the branch, current head, review threads, test evidence and remaining work. Before a PR exists, use the issue and pushed branch. With write permission, update one marked handoff note on the issue or PR when ownership changes. Otherwise give the owner the note and identify the missing write access. Link existing evidence instead of copying logs.

```text
[MonkeyRex handoff] <issue URL> · <PR URL if open>
Branch <name> | base <full SHA> | head <full SHA or no commits yet>
Scope <owned paths> | remaining <one concrete next action>
Evidence <test links and tested SHA> | pending <checks or thread links>
Blockers <dependencies or none> | work saved <pushed or outstanding>
```

Supply the [full assignment](../rules/dispatch.md#worker-handoff) separately through the verified Master channel. Keep credentials, private session details and sensitive logs out of GitHub notes. The durable ledger retains the reservation, provider identities and approval history. A public note cannot confer ownership. If the ledger is accessible only through the outgoing provider, verify a secure transfer to the approved coordinator before switching. Preserve existing claim history.

## Change providers safely

1. Pause new assignments for this issue and its paths. Keep the existing reservation counted against the repository cap. Inspect local or provider-only changes before stopping the old session. Preserve them on the assigned branch or via an approved recovery mechanism. Hold if work could be lost.
2. Confirm the former writer has stopped and cannot resume queued writes. Check the remote head, linked PR, open threads and evidence against the handoff. If the head moved, reconcile the delta first.
3. Under the dispatch lock, verify the replacement provider, exact model, cost authorization, capacity and dependencies. Transfer the reservation to one successor in the ledger, retaining the previous identity and history. Use the same issue, branch and PR. Recheck the head and ownership before editing. If delivery is uncertain, retain the reservation and investigate.
4. Resume from the first outstanding action. Reuse verified evidence only where it still applies. A new commit requires the applicable tests and independent review for that SHA. A provider change alone never resets review findings or justifies an empty commit.

## Example

A worker pushes a fix, opens a PR and runs out of quota before E2E. Master verifies the pushed head and records the missing E2E run. The provider confirms the old writer has stopped. After verifying the approved replacement, Master transfers the existing reservation. The next worker checks out the same head, runs E2E and links the result on the PR. The reviewer can continue without asking for a chat transcript.
