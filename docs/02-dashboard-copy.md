# Dashboard copy, self-hosted (BUILT 2026-11-07)

## Why

The Home Server Dashboard is a Muse artifact. Opening it depends on
Muse's app and service being up. James wants a second copy that opens
with neither.

## Shape

- A plain web page hosted on the ThinkCentre itself (the archive box
  already serves the house's light services), at its own LAN and
  tailnet addresses.
- Same tiles as the Muse dashboard: the ThinkCentre services plus
  handheld Cockpit, each tile a name, a status line, and a link.
- Static page, no database, no Muse involvement after the build.
  Status lines refresh only when something updates the file, or the
  page stays links-only and always accurate.
- The Backup Agent tile on this copy carries the start button
  (docs/03): one click starts the agent and lands James in its chat,
  no password, no fiddling.
- This dashboard gets its own private GitHub repo
  (jamescordrey-ops/home-dashboard), separate from this one, holding
  the page and the start service source.

## Passwords: none (James's call, 2026-11-07)

No password on the dashboard, no fiddling: open the page and you are
in. It stays tailnet-only, like everything else on that box. Service
passwords are not on the page either (links only); they stay in the
ThinkCentre credentials file and his password manager.

## Fallback copy

The handheld could host a second copy of the page later, so the
dashboard itself survives the ThinkCentre being down. Not part of the
first build.

## As built (2026-11-07)

- Repo: jamescordrey-ops/home-dashboard (private). Page, server, and
  systemd unit live there.
- On the ThinkCentre: /srv/home-dashboard, service home-dashboard,
  bound to the tailnet address only, port 8890:
  http://thinkcentre.tail30562a.ts.net:8890/
- Start button tested end to end: POST start returned the sign-in
  link and the agent came up; stop returned it to off.
