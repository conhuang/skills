---
name: auto-show-dev-preview
description: Automatically start the web app as a persistent local daemon server and surface an actionable Preview card (.url.json) whenever developing, debugging, or verifying UI or full-stack changes. Activate whenever live visual inspection of a web app is applicable during development so the user can inspect the running output directly in the Preview pane without asking.
---
# Auto-Show Development Preview

Whenever you are developing, modifying, or verifying UI, frontend, or full-stack changes in a web application where live inspection is applicable:

## 1. Run the App as a Persistent Local Daemon
- Prefer a single-port setup that works reliably through the Preview proxy without dev-server host-header rejections:
  - For full-stack apps with a backend API + compiled frontend (e.g., FastAPI/Flask/Express + React/Vite), build the frontend bundle (`npm run build`) and serve both UI and API from the backend on a single port bound to `0.0.0.0` when supported.
  - Check repository dev scripts or environment configs (e.g., `start_dev.sh`, `.env.dev`, `package.json`) and use configured dev/test cloud services when credentials are available in the environment; otherwise fall back to standalone local defaults (e.g., local SQLite/file storage, auth bypass for dev) and create any required local data directories.
  - For standalone frontend apps or other stacks, start the dev/preview server bound to `0.0.0.0` (ensuring host checks allow the Preview proxy if using Vite/Webpack).
- **Always** launch the server with `run_command` and `IsDaemon: true` so it remains running after the turn ends.
- If a preview server is already running from earlier in the conversation, rebuild and restart the existing daemon when needed instead of spawning duplicate listeners on the same port.

## 2. Verify & Surface the Preview Card
1. Confirm the server boots cleanly and verify the rendered page via the `browser` subagent (no runtime or console errors).
2. Create or update an actionable `.url.json` artifact in the conversation's artifact directory with `ArtifactMetadata` set to `UserFacing: true` and `RequestFeedback: false`:
   ```json
   {
     "url": "http://localhost:<PORT>",
     "title": "<App Name> (Dev Preview)",
     "description": "Local preview server for live inspection"
   }
   ```
3. Point the user to the Preview card in your response so they can open and inspect the live app in the Preview pane. Never tell the user to type `localhost` into their own computer's browser.

## 3. Keep Git Clean
- Do not include untracked local preview data (e.g., local SQLite databases, uploaded test files) or unintended build output in commits when opening PRs.
