# Reusable Agent Skills

Personal collection of repository-agnostic agent skills for automated code review, PR workflows, conflict resolution, and live development previews.

## Included Skills

| Skill | Description |
| :--- | :--- |
| [`auto-open-prs`](./skills/auto-open-prs/SKILL.md) | Runs a read-only `code-reviewer` subagent loop until `VERDICT: ACCEPT`, commits verified changes on a feature branch, pushes to `origin`, opens a GitHub PR, and posts the review as a PR comment. |
| [`auto-resolve-merge-conflicts`](./skills/auto-resolve-merge-conflicts/SKILL.md) | Automatically fetches the base branch, resolves git merge/rebase conflicts cleanly, verifies builds/tests, and pushes the updated feature branch. |
| [`auto-show-dev-preview`](./skills/auto-show-dev-preview/SKILL.md) | Builds/starts a web app as a persistent local daemon server, verifies it renders cleanly in the browser, and surfaces an actionable `.url.json` Preview card. |

## Usage

### Antigravity Plugin / Global Skills
- **Install as an Antigravity plugin:**
  ```bash
  agy plugin install https://github.com/conhuang/skills
  ```
- **Or copy/symlink into a workspace or global skills directory:**
  ```bash
  # Per-repository
  cp -r skills/* <your-repo>/.agents/skills/

  # Global (machine-local)
  cp -r skills/* ~/.gemini/config/skills/
  ```

## Repository Structure

```text
.
├── plugin.json
├── README.md
└── skills/
    ├── auto-open-prs/
    │   └── SKILL.md
    ├── auto-resolve-merge-conflicts/
    │   └── SKILL.md
    └── auto-show-dev-preview/
        └── SKILL.md
```
