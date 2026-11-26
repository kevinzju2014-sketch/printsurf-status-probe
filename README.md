# printsurf status probe

Public, zero-secret scheduled probe for `https://app.print-surf.com/healthz`.

- Runs on GitHub-hosted Ubuntu every 5 minutes.
- Requires HTTP 200 and JSON `ok=true`, `db.status=up`.
- On failure it opens an issue in this repository; GitHub sends notifications.
- When healthy again it comments and closes open probe incidents.

This repository intentionally contains no printsurf source code, credentials or customer data.

Last operational check: 2026-11-26.
