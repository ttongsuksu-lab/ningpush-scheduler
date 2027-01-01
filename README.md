# NingPush Scheduler

External GitHub Actions scheduler for the **NingChat test backend**.

This repository calls only:

`https://ningchat-push-test.onrender.com/api/internal/autonomous/run`

It does not call the production backend or modify the NingChat application code.

## Setup

1. In the GitHub repository, open **Settings → Secrets and variables → Actions**.
2. Create a repository secret named `NINGCHAT_AUTONOMOUS_TOKEN`.
3. Set its value to the same secret configured as `AUTONOMOUS_CRON_SECRET` on the **ningchat-push-test** Render service.
4. Do not put the token in this repository, workflow file, or logs.

The workflow runs every five minutes and can also be started manually from **Actions → NingPush Scheduler → Run workflow**.

GitHub scheduled runs can be delayed or skipped during periods of high GitHub Actions load. A successful HTTP response means the test backend accepted the request; check the Render logs and NingChat behavior to confirm processing.

## Scope and safety

- Target: test service `ningchat-push-test` only.
- The production service and `main` branch of the application repository are not changed.
- The backend's own scheduling rules and Firestore locks remain responsible for deciding whether work is due and preventing duplicate processing.
- Keep the repository secret private. Never paste it into an issue, commit, or chat message.
