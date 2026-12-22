# Pull request scope and lifecycle

## Before opening or reviewing
- Verify repository, title marker (default `[Agent]`, e.g. project can select `[Cursor]`), branch origin, target base, linked issue and draft state. A new PR cannot silently retarget itself or expand its role.
- Compute additions + deletions across the COMPLETE PR diff against its base (GitHub PR metadata; reconcile with file list). Include code, test and docs changes, not separate commit totals. Maximum 3,000 lines. Read metadata and filenames before loading full patch. Unknown/truncated stats or missing patches cannot be treated as complete.
- One PR = one independently buildable/testable/mergeable logical change or independent slice of an issue. Do not pull unrelated feature histories or unmerged dependencies into a direct-to-main PR.
- Oversized, incohesive or non-independent PR: post a single English `[<reviewer marker>] SCOPE HOLD` with counts, file count, SHA and reason; request smaller PRs in dependency order. Keep large branch as reference; do not automatically close, edit or fully review it. Do not repeat unchanged holds.
- For independent slices, branch from current base. For real dependencies, use a clearly labeled stacked PR against the dependency branch and merge prerequisites first; update/revalidate against target base before final independent review. Never split in a way that breaks build or forwards known defects.

## Body and review
- Use [PR template](../templates/pull-request.md): issue, scope, non-goals, dependency, actual acceptance/test evidence, relevant risks. Empty checkboxes and claims are not proof.
- Drafts are not ready for review or merge; notify opening if requested and wait for ready. Closed PRs: distinguish merged vs closed unmerged.
- For ready PRs and new commits, review actual full diff (or reviewed baseline plus complete delta, rechecking affected behavior and all prior threads). If base or diff changes materially, re-evaluate scope and all affected gates. Do not repeat full project audits.
- Unmarked PRs are read-only unless a specifically authorized metadata-only correction permits adding the prefix. Verify provenance, history, internal branch, issue and unchanged title/head/base immediately before update. Never infer origin solely from login or self-asserted text. If uncertain, ask owner rather than modifying.
- Every automation message is marked. Use deduplication and fresh rechecks before writes. Any write must comply with role authority and repository allowlist.
