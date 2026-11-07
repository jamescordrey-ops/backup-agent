# Start button (design stage, talk only as of 2026-11-07)

## Goal

James opens the dashboard copy (docs/02), clicks one link, and lands
in the backup agent's chat with the model picker available, without
Five being up or involved.

## Design

- A tiny always-on service on the ThinkCentre, separate from dsh
  itself. One job: receive the click, run agent-start.sh with a
  default window (4 hours unless changed), wait for dsh to answer,
  then redirect the browser to the dsh sign-in link.
- A Stop link next to it runs agent-stop.sh.
- Tailnet-only, like everything else on that box. The start link
  carries its own secret token; the dsh sign-in token stays separate.
- Off-is-the-lock is preserved: the button starts a timed window,
  the watchdog still force-stops a run whose timer goes missing.

## Risks and weak spots

- The button is a remote trigger for a full-access agent. Its secret
  link is a real credential and must be treated like one (never in
  this repo, never in chat logs beyond the delivery itself).
- If the ThinkCentre is down, the button is down with it. The PC SSH
  how-to note remains the manual fallback.
- Redirect depends on reading the fresh sign-in link from dsh's
  journal at start time; if a future dsh update changes that output,
  the button breaks until adjusted. Alternative: if the token proves
  stable across restarts long-term, the button can redirect to a
  fixed link instead.

## Alternative considered

Leave dsh running 24/7 and skip the button. Simpler, one click any
time, but it retires off-is-the-lock. James's pick so far is the
button; always-on stays on the table if he changes his mind.
