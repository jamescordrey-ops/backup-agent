# Dashboard copy, self-hosted (idea approved 2026-11-07, not built)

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
- The Backup Agent tile on this copy is where the start button
  (docs/03) would live.

## Open choice: passwords

The Muse dashboard keeps service passwords server-side behind
Reveal/Copy buttons. For the copy, James's leaning (and Five's pick)
is links only: no passwords on the page at all, they stay in the
ThinkCentre credentials file and his password manager. If Reveal/Copy
is wanted later, the page grows its own small login and the passwords
move server-side on the ThinkCentre. Decide before building.

## Fallback copy

The handheld could host a second copy of the page later, so the
dashboard itself survives the ThinkCentre being down. Not part of the
first build.
