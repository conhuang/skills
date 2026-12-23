---
name: auto-open-prs
description: Automatically run a read-only code-reviewer subagent loop until ACCEPT, then commit verified changes on a feature branch, push to origin, open a GitHub pull request, and post the reviewer's review as a PR comment without asking first. Activate whenever finishing a bug fix, feature implementation, or code change in a git repository.
---
# Auto-Review & Auto-Open Pull Requests

When you finish implementing and verifying a bug fix, feature, or code change on a feature branch:

## 1. Mandatory Pre-PR Subagent Review Loop
Before committing, pushing, or opening a pull request, **automatically** spin up a read-only `code-reviewer` subagent (via `define_subagent` with `enable_write_tools: false` and `invoke_subagent` with `Model: "inherit"`, `Workspace: "inherit"`).

Provide the subagent with:
- Context of the problem/feature and all modified/new files (plus related pipeline files to check for inconsistencies).
- The grading rubric below.

### PR Review Rubric
The reviewer subagent evaluates every change against 6 criteria:
1. **Correctness & Edge Cases**: Logic errors, null/empty/partial-input handling, error handling, external CLI/API flag correctness, and potential regressions in callers.
2. **Pipeline Consistency & Scope**: Changes stay focused on the goal while keeping tightly coupled code paths consistent (no half-fixed pipelines).
3. **Maintainability & DRY**: No copy-pasted logic across modules, clean helper/component seams, clear naming, and adherence to repository rules (e.g., `GEMINI.md`).
4. **Security & Safety**: No hardcoded secrets, command/SQL/path injection risks, or unsafe destructive actions.
5. **Backwards Compatibility**: Preserves existing public signatures, API contracts, and data schemas unless an intentional migration is included.
6. **Test Coverage & Verification**: Regression tests cover the bug/feature and realistic edge cases (including non-mocked smoke tests where practical), and all tests/builds pass.

### Verdict & Iteration Protocol
- The reviewer must start its response with either `VERDICT: REQUEST_CHANGES` (with numbered findings ranked by severity, file paths, line numbers, root cause, and suggested fix) or `VERDICT: ACCEPT`.
- The reviewer must not rubber-stamp real bugs or invent trivial nitpicks.
- If `VERDICT: REQUEST_CHANGES`: fix every valid finding, re-run tests/verification, and send the updated files back to the **same** reviewer subagent via `send_message` until it returns `VERDICT: ACCEPT`.
- When returning `VERDICT: ACCEPT`, the reviewer must include a concise, PR-ready review summary covering:
  - The final verdict (`VERDICT: ACCEPT`)
  - Brief evaluation across the 6 rubric criteria
  - Findings caught and resolved during earlier `REQUEST_CHANGES` rounds (if any)
  - Any notable non-blocking observations or verification notes

## 2. Automatic Commit, Push, PR Creation & Review Comment
Once the reviewer subagent returns `VERDICT: ACCEPT` and all required tests/verifications pass:

1. **Do not ask the user** whether they want you to commit, push, or open a pull request.
2. Commit the changes on the dedicated feature branch (never push or merge directly to `main`).
3. Push the branch to `origin`.
4. Open a GitHub pull request targeting the base branch (e.g., `main`) via `gh pr create` with a clear summary of root cause, changes, review iterations, and verification (or target the existing open PR if one already exists for the branch).
5. Post the `code-reviewer` subagent's review as a comment on the PR using `gh pr comment <pr-number-or-url> --body-file -` (prefer `gh pr comment` over `gh pr review --approve` because GitHub disallows approving your own PR). Format it clearly (e.g., headed with `## Automated Code Review`) including the final verdict, rubric assessment, any issues resolved during review iterations, and verification notes.
6. Bookmark the pull request URL as an actionable `.url.json` artifact (`UserFacing: true`) and summarize the outcome concisely.
