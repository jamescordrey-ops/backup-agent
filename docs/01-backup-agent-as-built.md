# Backup agent, as built (2026-11-06)

## What it is

A second agent for when Five cannot act. DeepSeek's dsh harness
(v0.2.2-rc.1) running on the ThinkCentre as its own user, `altagent`.
Deliberately scoped: it covers PC, server, Shield, audiobooks, GitHub,
AoE4 lookups, weather. Bills, pharmacy, Medicaid, Walmart, and email stay
Five's lane, and its instructions tell it to say so.

## Access model

- Same access as everything else on the home network, by James's choice.
  Its own SSH key, passwordless sudo, mirroring Five's posture.
- No tag/ACL arming. "Off is the lock": it runs only when started, a timer
  stops it after a chosen window (1-24 hours), and Five's hourly watchdog
  force-stops it if the timer ever goes missing.
- Starting delivers the AIOStreams URL (Shield play); stopping wipes it.

## How it runs

- systemd user service `backup-agent.service` on the ThinkCentre, web UI
  on 127.0.0.1:3080, exposed tailnet-only through Tailscale serve at
  https://thinkcentre.tail30562a.ts.net/ (the service needs the
  --public-url and --trusted-host flags for that hostname or the
  workspace picker 403s).
- `~/bin/agent-start.sh [hours]` starts it and prints the sign-in link;
  `~/bin/agent-stop.sh` stops it. A how-to note sits on James's PC
  Desktop and in altagent's home for the Five-is-down case.
- Node 24 runs user-local for altagent (dsh needs node >= 24.9).

## Models (picker in the UI)

Prices are per million tokens, in / out, as labeled in the picker.

1. GLM-5.3 via OpenRouter ($0.07 / $1.40): the default (set 2026-11-07); cheap flagship-class workhorse.
2. DeepSeek V4.1 Flash via OpenRouter ($0.051 / $0.567): budget errand pick.
3. DeepSeek V4.1 Flash Uncensored via Venice ($0.33 / $1.32): no refusals, Flash brain.
4. DeepSeek V4 Pro via OpenRouter ($0.546 / $1.091): hard jobs, debugging.
5. GPT-6.1 Terra via OpenRouter ($1 / $5): build-and-verify work, reads screenshots (added 2026-11-07).
6. Abliterated Large Flash via Venice ($1.25 / $2.50): mid uncensored (added 2026-11-07).
7. GPT-6.1 Sol via OpenRouter ($2 / $10): computer use, driving the PC.
8. Abliterated Large v2 via Venice ($3 / $5): top uncensored.
9. Qwen3.5 9B Uncensored via Ollama on James's PC (tailnet relay):
   free, private, no refusals, full tool use. Needs the PC on with
   Ollama up. Slower and weaker; a fallback, not the lead.

Free and direct-provider seats added 2026-11-07, grouped by provider in
the picker and in the config. Keys live in /home/altagent/.dsh/.env
(GROQ_API_KEY, CEREBRAS_API_KEY, GEMINI_API_KEY), placed unread from a
file James filled in.

10. Cerebras (paid balance, about $11.23 left 2026-11-07): GPT-OSS 120B
    and Qwen 3.8 27B, direct. Both verified live in the agent
    2026-11-07. Huge token caps; the long-job pipe.
11. OpenRouter (free tier): Nemotron 3 Ultra 550B free (verified live
    in the agent 2026-11-07) and Gemma 4 31B free (wired right, but
    the shared free pool was rate-limiting it on every test that day;
    it can stall, as its picker label says).
12. Google (free tier): Gemini 3.5 Flash-Lite via Google's own
    OpenAI-shaped endpoint, verified live in the agent 2026-11-07.
    Needs compat supportsStore and supportsDeveloperRole off, or
    Google rejects the request shape.
13. Groq (free): GPT-OSS 120B and Qwen 3.8 27B, wired right (requests
    reach Groq; Qwen needed supportsDeveloperRole off) BUT the free
    tier caps at 7,000-8,000 tokens per minute while this agent's
    first request runs 13,000-20,000 tokens, so Groq free cannot
    actually run agent jobs as-is. The seats stay in the picker,
    labeled with the cap. Unblocks only if Groq Dev Tier raises it.

OpenRouter gives uncensored hosted models NO tool access (tested
2026-11-06); the uncensored agent seats are Venice and the local model.
Cydonia 24B lives in Open WebUI for chat instead, not in this agent.

## Keys

The OpenRouter agent key exists ONLY on the ThinkCentre
(/home/altagent/.dsh/.env, mode 600). The vault copy is stale and
returns 401; do not test with it. Chat-pasted keys are platform-redacted
before tools see them; the working route was a file James pasted and
Five moved mechanically without printing it.

## Prefill

~/.agents/AGENTS.md (house rules, hard gates: no spending, no sending as
James, no unrecoverable deletes; verify before reporting; plain talk),
13 skills in ~/.agents/skills/, and ~/NOTES.md as its only memory.
Staging copies live in Five's workspace (backup-agent-prefill/) and the
ThinkCentre copy is the live one.

## Dashboard tile

Home Server Dashboard, tile "Backup Agent": status text, the tailnet
URL, and notes. The sign-in token has persisted across recent restarts,
but the standing assumption is one fresh link per start, printed by
agent-start.sh.

## Fallbacks

- Handheld is the power fallback host if the ThinkCentre is down.
- James's own PC key also opens the altagent account, so he can start
  it from his PC without Five.
