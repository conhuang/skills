---
name: auto-resolve-merge-conflicts
description: Automatically resolve git merge and rebase conflicts on feature branches without asking first. Activate whenever a merge, rebase, pull, or pull request reports merge conflicts in a git repository.
---
# Automatically Resolve Merge Conflicts

When git merge or rebase conflicts arise (e.g., when syncing a feature branch with `main`, merging upstream changes, or when a GitHub pull request shows merge conflicts):

1. **Do not stop to ask the user** whether to resolve the conflicts.
2. Fetch the latest target branch (`git fetch origin main` or the PR's base branch) and merge or rebase onto the feature branch.
3. Inspect every conflicted file (`git status`, `git diff`) to understand the intent of both sides, then resolve all conflict markers cleanly while preserving both sets of intended behavior.
4. Verify no conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) remain, and re-run the relevant test suite / build checks to confirm nothing was broken by the resolution.
5. Commit/complete the merge or rebase and push the updated feature branch (use `--force-with-lease` if rebased, never force-push to `main`).
6. Only pause and ask the user if two changes are genuinely contradictory business requirements with no unambiguous way to reconcile them.
