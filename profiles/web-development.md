# Web / application development profile

Read approved product UX and architecture, accessibility, API contracts, data schema, deployment and support targets. Apply only to affected components.

- Validate actual user flows through real browser, mobile or API paths; include loading/error/empty states, retry behavior, input validation and permission boundaries.
- Preserve authentication/authorization, data integrity, privacy, tenant isolation and secrets. Test negative access paths and avoid exposing sensitive fields to clients or logs.
- Changes to storage/API contracts need migration, compatibility, idempotency and rollback evidence where applicable. For money/date/timezone or concurrency-sensitive behavior, verify boundary cases, precision and consistency.
- UI: preserve design and usability, responsive layouts and accessibility (keyboard/focus/semantic status); use realistic interaction tests rather than solely internal state flags.
- Verify relevant build/typecheck/lint/unit/integration/E2E, production deployment path and applicable browser/device targets. Do not represent mock-only success as production verification.

No unrelated redesign, dependencies or infrastructure changes. Keep one independent logical change per PR.
