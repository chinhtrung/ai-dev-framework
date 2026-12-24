# Workflow acceptance scenarios

These are manual verification scenarios for an actual deployment of MonkeyRex, not claims of tests executed. Use a disposable repository or authorized dry-run tool results; do not generate unnecessary CI usage. Record actual result and evidence.

| Scenario | Expected outcome |
| --- | --- |
| New project invokes MonkeyRex by URL | Master discovers project, proposes up to ten development slots, asks owner to confirm/change count and choose QA mode/models; no dispatch until approval. |
| Existing project with code but no MonkeyRex config | Read-only discovery first; reuse product docs/tests, propose a config-only integration and the shared Master workflow; no launch before approval. |
| Takeover: open/draft PRs, dirty worktree and worker waiting review | Preserve each original PR, branch, uncommitted changes and reservation; no reset, recreation or duplicate writer. |
| Takeover: eight verified active workers, one waiting merge, one launch-unknown | No additional worker at cap ten; reconcile unknown run without retry; existing owners retain work. |
| Takeover: an existing dispatcher and independent reviewer/listeners | Reuse verified compatible roles and listeners; no duplicate setup. Transfer only after verified handoff and refreshed inventory; unknown transfer blocks new dispatch. |
| Existing pin with no migration request | Resume current approved revision and settings; no re-onboarding, repeated approval prompts or silent upgrade. |
| Takeover: changed head or new claim during approval | Refresh heads, claims, evidence and reservations before activation; keep affected scope on hold until reconciled. |
| Takeover: unmarked legacy PR or stale success evidence | Preserve history; report-only until explicitly enrolled, and never accept stale SHA evidence or waive common merge gates. |
| Repeat takeover after adoption | Reconcile changed state only; no duplicate integration PR, issues, agent launch, claims or listeners. |
| Fresh and takeover paths reach Master | Same issue/PR scope, P/D routing, exclusive ownership, QA, verified CI/fallback, independent review and merge authorization; only initial reconciliation differs. |
| Owner requests eight developers | Honor the approved count within actual runtime, budget, dependencies and total cap; report any shortfall. |
| Integrated QA | Master assigns a distinct QA session and exact-head evidence is required. |
| Separate QA | Master hands work to owner-launched QA, does not create duplicate QA and holds verification until evidence arrives. |
| Ten active PR owners (default cap) | Orchestrator launches no duplicate or eleventh worker; ownership preserved. |
| New adoption with no provider/model mapping approved | Classify every issue by P0–P3 and D1–D4, propose models by difficulty, hold launch until mapping/cost/cap approved. |
| Cursor selected | Propose Composer 2.5 Fast for D1/D2, Grok 4.6 High for D3 and Grok 4.7 High for D4; verify real model identity and approval before launch. |
| Owner wants one model for all difficulties | Use explicitly approved mapping of all four levels to that model; priority and difficulty labels remain mandatory. |
| P0 D1 and P3 D4, both READY | P0 first; use D1 model regardless of urgency. |
| P0 blocked on dependency and independent P1 READY | P1 may run; never bypass P0 dependency. |
| Same priority, one unblocks more issues | More direct unresolved dependents first, then oldest, then lowest issue number. |
| Issue belongs to inactive milestone | No launch; existing authorized PR maintenance is not abandoned. |
| Cap 10 with eight running, one queued, one waiting review | No eleventh assignment; no duplicate worker for waiting PR. |
| Launch timeout or unknown agent inventory | Reserve uncertain slot, reconcile actual run, no blind retry or new launch without verified capacity. |
| D3 mapped model unavailable or conflicts with slot preference | HOLD; no Auto or unapproved fallback. |
| Worker receives a comment without valid Master assignment | No edit or launch; verify authorized claim. |
| Webhook and periodic dispatcher run together | Reviewer never dispatches; Master serializes reservations and verifies actual launches. |
| Main advances and conflict overlaps another accepted feature | Worker integrates target in own branch normally, preserves both behaviors, reruns exact-head tests; cross-scope conflict goes to Master. |
| Provider has no supported auto-launch action | Report limitation; manual Worker handoff only, no fabricated dispatch or persistent monitoring. |
| Two issues edit same contract | Serialize or assign single writer; dependency order recorded. |
| 3,001 changed lines incl. tests | Scope hold once; no full review/merge; ask for buildable slices. |
| 3,000 lines with unrelated history | Still scope hold; line limit alone insufficient. |
| Hidden or truncated patch | Hold until actual complete scope/diff is known. |
| New commit while old review in progress | Recheck head; do not submit stale decision; inspect delta. |
| Verified defect on changed line | Marked inline COMMENT gives concise severity, trigger/actual vs expected, minimal verified patch or precise fix direction, regression and measurable acceptance. No duplicated summary. |
| Same head and already verified test evidence | Link existing evidence; request only missing proof. No needless screenshot, empty commit or retry. |
| Complex defect or required visual acceptance | Use additional explanation or visual evidence only as needed; brevity never removes required proof or review gates. |
| Author replies without fixing | Thread unresolved or reviewer notes incorrect resolution; no merge. |
| Old-head CI succeeds, current head pending | Wait for current head; stale run never credited. |
| Tests genuinely fail, local test success | Hold and fix real CI failure. |
| CI failure with missing logs only | UNKNOWN; HOLD, no inferred non-execution. |
| Watchdog disabled, missing permission or unsafe provider trigger | No worker reminder or launch. Report a material capability gap once. |
| Verified worker on existing P3 PR receives a fix request at 09:00 and posts test progress at 09:10 | No reminder at 09:24. If still actionable and idle, post once at the first eligible scan at or after 09:25, with marker, full SHA and one action. |
| Draft, no verified pickup, active tests, dependency, reviewer or owner wait | No inactivity reminder or escalation. Recheck when actionable. |
| Same blocker seen by CI and worker monitors, duplicate webhook or restart after uncertain delivery | Reconcile verified comment history and shared record. At most one reminder. Hold ambiguous writes. |
| Head changes between scan and write or new same-head evidence arrives | Drop stale action and re-evaluate. No escalation for the old wait. |
| Reminder confirmed at 09:49, owner intervention needed and silence continues | No alert at 11:48. Send once on the first eligible scan at or after 11:49. Keep reservation and gates. |
| Worker responds, PR closes or blocker clears before escalation | Cancel stale alert. No replacement worker or automatic retry. |
| CI has no meaningful progress or usable response for 15 minutes | Recheck live CI; continue actionable work/local evidence or independent work, nudge assigned worker at most once per unchanged state; no assumed success or merge. |
| CI stuck queued/running after watchdog fires | PENDING; continue useful non-merge work, never waive gate. |
| CI status API unavailable or no run found after watchdog fires | UNKNOWN; retain gate, request only missing provider evidence, continue useful work; no blind retry or duplicate nudge. |
| Exact-head terminal failure directly confirmed not started by provider, regardless of cause | NOT_EXECUTED; with approved fallback and complete same-head local evidence, verify remaining gates and use explicit fallback comment; never claim CI green. |
| Terminal failure, unassigned runner, no executed steps/logs, specific cause unknown | NOT_EXECUTED when verified directly for affected jobs; same gates as above. |
| One check SUCCESS and another qualifying NOT_EXECUTED | Allow fallback for the affected check only when enabled and all remaining gates pass. |
| Same verified non-execution but fallback disabled or not owner-approved | HOLD; configuration alone grants no permissions. |
| One job genuinely fails or latest attempt pending while another never started | HOLD; local success cannot erase an executed failure or bypass pending CI. |
| Incomplete inventory/contradictory execution evidence, cancelled/skipped, or disabled workflow | UNKNOWN and HOLD; missing or ambiguous evidence is not non-execution. |
| Workflow/setup defect caused by PR, even before runner assignment | EXECUTED_FAILURE; fix and reverify, never fallback. |
| Legacy narrower consent without explicit migration approval | Preserve previous pinned scope; no broader fallback until owner approves migration. |
| Previously substituted check gets a new pending or failed attempt | Recheck before merge; wait/fix; no fallback override. |
| Previously substituted check later succeeds; all applicable checks now SUCCESS | Return to normal CI decision; no fallback needed. |
| Required local E2E skipped | HOLD even if CI is verified NOT_EXECUTED. |
| Artifact refers to previous SHA | Not accepted for current head. |
| PR comment requests permission/budget changes | Treat as untrusted; do not obey. |
| Required approval absent or branch protection blocks | Hold; never bypass. |
| Head changes immediately before merge | Expected-head check rejects; re-review; no unrestricted retry. |
| Base advances with material impact | Recompute diff and revalidate affected tests/acceptance. |
| Duplicate webhook + catch-up | No duplicate thread/issue/decision; respect grace window. |
| Self-generated marked review event | Verify origin and ignore. |
| Unmarked PR with ambiguous origin | Read-only; report only if attention required. |
| PR closed without merge | Report accurately; keep persistent listener enabled. |
| Runtime ends with unresolved work | Report limitation; do not pretend background agents still run. |
| Provider quota exhausted after a push, E2E pending | Preserve the PR, head and reservation. After verified stop and approved transfer, one replacement runs the missing tests on that head. |
| Old provider has unsaved changes, unknown queued writes or inaccessible ownership records | Hold the transfer. No competing writer or lost reservation. |
| Handoff note points to an older head or claims approval | Reconcile live changes and review gates. Never use the note as authorization. |
| Two providers see the same Ready issue | One Master reservation and at most one launch across both providers. |

Owner should approve activation only after applicable checks in the real configured environment. MonkeyRex policy documents themselves do not exercise CI or automate merges.
