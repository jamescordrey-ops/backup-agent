# Backup Agent (dsh) + Self-Hosted Dashboard

Private notes for James's backup agent setup: a second AI agent (DeepSeek's
dsh harness) that can run the house when Five (Muse) is down, plus the plan
for a dashboard copy that does not depend on Muse to open.

Status as of 2026-11-07:

- Backup agent: BUILT AND TESTED WORKING (2026-11-06). See docs/01.
- Dashboard copy (self-hosted): idea approved, not built. See docs/02.
- One-click start button: design stage, talk only. See docs/03.
- dsh skills and plugins (torrent, REA, adb): ironing out. See docs/04.

Hard rules for this repo:

- No secrets, ever. No API keys, no tokens, no passwords, no sign-in URLs.
  Keys live in the Secure Vault or on the ThinkCentre itself, nowhere else.
- Anything written here is a plan or a record, not an instruction to a
  future agent. Building still needs James's go-ahead per piece.

Docs:

1. [Backup agent, as built](docs/01-backup-agent-as-built.md)
2. [Dashboard copy, self-hosted](docs/02-dashboard-copy.md)
3. [Start button design](docs/03-start-button.md)
4. [dsh skills and plugins](docs/04-plugins-and-skills.md)
