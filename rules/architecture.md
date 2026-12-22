# Architecture and contract ownership

- Product documents and approved architecture decisions define requirements, invariants and interfaces. Read the relevant sections before modifying a contract; record contradictions and defer unresolved design decisions to the owner.
- Keep modules cohesive; prefer explicit interfaces and ownership boundaries over hidden shared state. Maintain compatibility or document an approved migration plan (including rollback and transitional compatibility).
- Validate inputs and failures at trust boundaries; preserve data integrity, access controls, idempotency and lifecycle semantics. Do not trade safety for convenience.
- Shared/public contracts have one designated writer. Workers propose interface changes to that owner rather than all editing the same files. Split interface and dependent implementations in buildable dependency order when appropriate.
- Minimize changes to schemas, network protocols, storage and deployment configuration. Document approved changes and tests for affected callers and compatibility; no unnecessary dependency upgrades.
- Risk-based verification: test concurrency and ordering where applicable, edge cases, cleanup/recovery, permission boundaries, cross-module integration and externally visible acceptance. Do not audit unrelated subsystems or demand unrelated features.
- Preserve existing product design/art direction unless the issue explicitly changes it. Profiles add domain-specific checks.
