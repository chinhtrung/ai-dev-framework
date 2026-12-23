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
- At the configured CI idle threshold (default 15 minutes), apply the [anti-idle watchdog](testing-and-ci.md#anti-idle-watchdog-default-15-minutes) during actual active polling or catch-up. A single concise nudge to the assigned developer may be used when authorized and useful; deduplicate against the same head/waiting state. Time passing alone is not new CI evidence and never authorizes merge.
- New evidence or changed blocker may trigger action; time passing alone is not new evidence. Report a newly overdue review once under configured threshold, not every scan.
- Persistent webhook remains enabled after successful/empty/failed runs; do not pause/delete it unless owner requests or system explicitly mandates. If a tool is unavailable, retain hold and report material capability loss; don't invent background monitoring.
- Use authorized credentials/tools only; where no supported listener exists, poll while session remains active at configured interval (default 5 minutes). Do not claim polling continues after runtime exits.

## Communication
Reviewer technical output is English by default; owner updates use configured language. Include PR link, exact SHA, meaningful progress/blocker and next action. No notification for unchanged state or self-generated events. Never send extra notifications to unrelated apps.
