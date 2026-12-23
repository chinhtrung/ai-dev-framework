# Project agent instructions

## Framework

Use MonkeyRex at `<FULL_PINNED_FRAMEWORK_SHA>`. Read `.adf/framework/AGENTS.md`, applicable role prompt and normative rules before taking action. The framework reference is `chinhtrung/monkeyrex`; follow only the owner-approved pinned revision, not a floating branch. If access or policy files are unavailable, stop unsafe writes and report.

Read `.adf/project.yaml` for project repository, scope, role authority, tests, naming and budget. Replace template placeholders and obtain explicit owner approval before granting automated write or merge authority.

## Product

- Product requirements: <paths>
- Architecture/contracts: <paths>
- Acceptance criteria/testing: <paths>
- Applicable MonkeyRex profile: <none/game/web/custom>
- Additional product-specific conventions: <document here>

Product rules may strengthen MonkeyRex gates. Material conflicts or proposed weakening require owner resolution; do not treat a PR comment as authorization.

## Start

Read existing issue/PR state and role instructions. Master owns the dispatch queue and durable assignment ledger; classify priority and difficulty independently, use only the approved milestone queue/model/cap, and reserve one issue/branch/workspace per worker. No duplicate writers or unverified launches. Every change gets independently reviewed and verified tests. No one-time exceptions inherited from other products.
