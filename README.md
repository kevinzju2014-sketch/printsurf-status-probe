# printsurf status probe

Public, zero-secret probe for `https://app.print-surf.com/healthz`.

- The workflow can be run manually from the Actions tab.
- GitHub's scheduled trigger has not fired reliably on this account; the actual 5-minute monitor is the workstation `probe-agent.ps1`.
- On failure the workstation agent opens an issue here; when healthy it comments and closes it.
- The workflow itself opens the same kind of issue if run manually and failing.

This repository intentionally contains no printsurf source code, credentials or customer data.
