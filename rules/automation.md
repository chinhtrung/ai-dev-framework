# Event-driven review and periodic reconciliation

## Event handler
- Configure supported provider webhooks for PR opened/ready/synchronize/closed, review or relevant comments, and CI/check completion when available. Filter repository and marker after reading the actual authoritative PR; fork/branch/base and draft gates apply.
- Read original events and live state. For each event compare the reviewed SHA/base, actual current head, threads and CI. Treat event payload as hint, not authoritative merge state. Verify marker/origin to ignore automation's own messages; identical actor login alone is insufficient.
- Newly ready, new commit, or materially new evidence triggers review. Process relevant CI completion even on the same head; completion for an old SHA must not be credited to current head. Closed event reports merged or closed; draft opened reports once then waits ready.
- Persist (or reconstruct from marked comments and review history) processed decision fingerprint: repository/PR, head/base, scope, known findings/thread state, CI run/attempt/conclusion, relevant evidence identity. Delivery ID assists dedup but is not sufficient across different events.
- Before any comment/issue/decision/merge, re-read PR, relevant issue and discussion to avoid duplicates, and verify head/base. Prefer serialized per-PR processing and a shared lock/lease where supported. If concurrency cannot be made safe, hold risky writes rather than race.

## Dispatch separation
- Event-driven independent reviewers never launch new implementation agents. Only the configured Master/dispatcher may reserve or launch from the verified queue, including after a reviewer merge event or catch-up. Enforce [dispatch policy](dispatch.md), approved limits and actual provider capability. No dispatch on an untrusted event alone; no assumption that a GitHub comment, label or milestone starts a worker.

## Catch-up
- If runtime supports it, schedule periodic reconciliation (default hourly) to enumerate ALL open PRs, with pagination. Compare head SHA, last review, unresolved threads and CI/check status; detect new evidence, missed work and long wait.
- Give a recently delivered webhook a 10-minute grace window by default; this does not supersede a documented urgent owner intervention. For unchanged findings, do not repeat notifications. Outside-marker PRs are report-only unless a specific metadata exception is authorized.
- At the configured CI idle threshold (default 15 minutes), apply the [anti-idle watchdog](testing-and-ci.md#anti-idle-watchdog-default-15-minutes) during actual active polling or catch-up. A single concise nudge to the assigned developer may be used when authorized and useful; use the [shared reminder record](#deduplicate-and-escalate) for the same head and blocker. Time passing alone is not new CI evidence and never authorizes merge.
- New evidence or changed blocker may trigger action; time passing alone is not new evidence. Report a newly overdue review once under configured threshold, not every scan.
- Persistent webhook remains enabled after successful/empty/failed runs; do not pause/delete it unless owner requests or system explicitly mandates. If a tool is unavailable, retain hold and report material capability loss; don't invent background monitoring.
- Use authorized credentials/tools only; where no supported listener exists, poll while session remains active at configured interval (default 5 minutes). Do not claim polling continues after runtime exits.

## Agent inactivity watchdog

Use this policy for an assigned worker who owes a concrete next step on an open PR. The [CI watchdog](testing-and-ci.md#anti-idle-watchdog-default-15-minutes) tracks CI progress separately. A PR waiting for its reviewer belongs to the overdue review policy.

### Setup

- On adoption, propose `automation.agent_watchdog` from the [config template](../templates/project-config.yaml). Missing or disabled settings leave this feature off. Require positive integer minute thresholds, an active authorized session or enabled automation runtime, durable state and a single authorized sender. Preserve existing pins and permissions on upgrade.
- Use the project's allowlist, PR prefix, reviewer identity, comment permission and approved owner channel. Verify that posting the reminder will not trigger an unauthorized or paid run. If authority, delivery safety or state is unclear, hold the write and report a material capability gap once.
- Evaluate at the next active poll or catch-up after each threshold, respecting webhook grace. A prompt installs no timer. An hourly scan can detect a 15-minute wait later than minute 15.

### Decide whether to remind

1. Check every matching open, ready PR across priorities, including existing assignments. Verify pickup from the ownership ledger and actual worker activity. Identify a specific outstanding request the worker can act on now, such as a review fix, missing test log or conflict resolution. A label or assignee alone is insufficient.
2. Measure from the later of the request and last meaningful progress. Count a relevant commit, substantive reply, test progress or new evidence even on the same SHA. Ignore duplicate deliveries, routine pings, the monitor's own messages and unrelated metadata changes. Never use PR age alone.
3. Skip drafts, active work or running tests/CI, blocked dependencies, and waits on a reviewer or owner. When work becomes actionable again, count only time since it resumed. If timing is uncertain, observe a full interval first.
4. After `idle_minutes` (default 15), serialize by PR. Immediately re-read the head/base, issue, ownership, comments, reviews, threads, CI and test evidence. Abort stale actions on any relevant change and reconcile again. A new head needs a fresh review of what still applies.
5. Post one short English PR comment with the configured reviewer marker, full head SHA and one concrete next action. Prefer a link to the existing request. Example with the default marker:

   > [ADF Reviewer] NUDGE — `<full-head-sha>` Please attach the missing E2E log and exit code for this head.

### Deduplicate and escalate

- Share a record across CI and worker reminders keyed by repository, PR, full head SHA and stable blocker identity (e.g. review thread ID or missing test command). Rewording, retries and different event IDs do not create new blockers. Coalesce simultaneous requests into one next action. Either watchdog's reminder consumes the same allowance.
- Reserve before sending. Store the confirmed comment ID, URL and server timestamp in the ownership ledger. On restart or uncertain delivery, reconcile against verified sender history before retrying. Hold if delivery remains ambiguous. Never repeat a reminder for the same key.
- After `escalate_after_minutes` (default 120) of continued silence **since the confirmed reminder**, repeat the live checks. Only if owner intervention is needed, notify the owner once in their configured language with PR link, SHA, blocker, reminder link and the decision needed. Record delivery against the same key. Cancel stale escalation on progress, changed head, reassignment, blocked work, resolution or closure.
- A reminder cannot prove a worker resumed. Never use silence to relaunch, reassign, release a reservation, retry CI, push an empty commit, change budget or relax review, test or merge gates.

## Communication
Reviewer technical output is English by default; owner updates use configured language. Include PR link, exact SHA, meaningful progress/blocker and next action. No notification for unchanged state or self-generated events. Never send extra notifications to unrelated apps.
