# Backup Agent (dsh) + Self-Hosted Dashboard

![License](https://img.shields.io/github/license/jamescordrey-ops/backup-agent) ![Last commit](https://img.shields.io/github/last-commit/jamescordrey-ops/backup-agent) ![Top language](https://img.shields.io/github/languages/top/jamescordrey-ops/backup-agent) ![Stars](https://img.shields.io/github/stars/jamescordrey-ops/backup-agent)


Notes on the backup agent setup: a second AI agent (DeepSeek's
dsh harness) that can run the house when Five (Muse) is down, plus the plan
for a dashboard copy that does not depend on Muse to open.

Status as of 2026-11-07:

- Backup agent: BUILT AND TESTED WORKING (2026-11-06). See docs/01.
- Dashboard copy (self-hosted): BUILT 2026-11-07 in its own repo
  (jamescordrey-ops/home-dashboard), live on the ThinkCentre at
  port 8890, tailnet only. See docs/02.
- One-click start button: BUILT with the dashboard, no password,
  tested end to end. See docs/03.
- dsh add-ons: Navigatorr and torbox-mcp picked; REA and the Shield
  adb MCP queued behind them. Real-Debrid scratched (TorBox only).
  See docs/04.

Hard rules for this repo:

- No secrets, ever. No API keys, no tokens, no passwords, no sign-in URLs.
  Keys are managed outside this repo.
- Anything written here is a plan or a record, not an instruction to a
  future agent. Building still needs James's go-ahead per piece.

Docs:

1. [Backup agent, as built](docs/01-backup-agent-as-built.md)
2. [Dashboard copy, self-hosted](docs/02-dashboard-copy.md)
3. [Start button design](docs/03-start-button.md)
4. [dsh skills and plugins](docs/04-plugins-and-skills.md)
