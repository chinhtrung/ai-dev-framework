# 🤝 Contributing to MonkeyRex — AI Development Framework

Thank you for helping improve MonkeyRex. The rules below apply to contributions to **chinhtrung/monkeyrex itself**, not to projects adopting MonkeyRex.

## Pull request process

1. Discuss a substantial proposal in an issue first. Check existing issues and PRs for duplicates.
2. Fork the repository and create a focused branch from current `main`.
3. Make one independent logical change. Include documentation and relevant regression/acceptance scenarios.
4. Open a PR into `main`. Describe the problem, approach, scope, validation results and any risks.
5. Address review feedback and keep the branch current. The sole code owner, @chinhtrung, must personally approve the latest reviewed change before merge.

## Mandatory gates

- Maximum **2,000 changed lines**: GitHub PR additions + deletions across the entire diff, including docs, tests and configuration. Exactly 2,000 is allowed; 2,001 is not. Split larger changes into independent, dependency-ordered PRs.
- No direct commits or force pushes to `main`; no force merge or bypass of repository protection. Do not alter or disable the required checks or CODEOWNERS to avoid review.
- All required checks must pass and review conversations must be resolved. New changes require renewed maintainer review.
- The contributor cannot approve their own PR; AI-generated reviews or approval comments are not substitutes for the maintainer's actual GitHub approval.
- Never include credentials, private project information or unrelated generated artifacts.

The maintainer decides whether to merge. MonkeyRex's default scope limit for downstream projects remains 3,000 lines; this repository uses the stricter 2,000-line contribution limit.
