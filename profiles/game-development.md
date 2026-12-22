# Game development profile

Supplement the core rules with the project's approved game design, technical design, art direction, gameplay specifications, platform and test environment. Keep each issue narrow; the profile is not permission to expand scope.

For affected gameplay changes, verify relevant:
- Authoritative simulation/state, deterministic or bounded timing, collision/range/damage and inventory invariants, input validation, positive/negative paths, edge and recovery states.
- Multiplayer: real host/client or separate browser contexts; admission, disconnect/reconnect, ownership, stale messages, replication/order, visibility/concealment and no hidden information leakage. Test shipping path when acceptance requires; fixture-only success cannot substitute.
- Lifecycle: lobby/start, active gameplay, KO/death, match finish, rematch, player removal, reset/cleanup of effects and controls.
- Feedback and UX: readable state, effect timing, accessibility where applicable, actual rendered UI/device behavior. Debug instrumentation may support but not replace assertions of player-visible behavior.
- Performance/regression: relevant budgets and device/browser targets, resource lifetime, client/server build and native/container delivery if required.
- Assets: preserve approved art direction, source/import/export pipeline, licenses and existing assets; no unrelated aesthetic edits or asset replacement.

Use measurable, issue-specific tests. Do not require every category for every PR; document why categories are relevant or not. Project requirements determine exact timings, mechanics, player counts, toolchain and shipping tests (not this framework).
