# dsh skills and plugins (ironing out, 2026-11-07)

## How dsh grows

dsh (DeepSeek Harness, Cordis runtime) is built as "everything is a
plugin": models, tools, skills, and interfaces are all plugins. Four
routes matter for this setup:

1. **Skills**: text playbooks in ~/.agents/skills/. The agent already
   has 13 of James's. Adding one is dropping a folder in.
2. **MCP servers**: dsh takes MCP integrations. A server we already
   trust can plug in as real tools instead of shell guesses.
3. **Market plugins**: the community hub at dsh-plugin.org indexes
   GitHub repos tagged dsh-plugin (22,000+ listed, community-run,
   unofficial). Install is `dsh plugin --profile web add <source>`,
   which forwards pnpm inside the web profile directory; dsh loads
   and registers the plugin at startup. Categories include tools,
   skills and agents, integrations (MCP), models, workflow.
4. **Programs on the box**: the agent drives whatever is installed
   (qBittorrent, adb platform-tools, RE tools), locally on the
   ThinkCentre or over SSH on the PC for heavy work.

## Standing rule before any install

A plugin is code running inside an agent that holds passwordless
sudo on three machines. Market "verified" labels are the hub's own
claim, not an audit. So: read the source first, pin the version,
prefer plugins we write ourselves or servers already in the house.
Same protocol used for the Shield adb MCP (audited, pinned commit).

## Candidates

### REA (Reverse Engineer Anything) — James's ask, 2026-11-07

- REA (by morluto, MIT) is itself an MCP server with ~170 inspection
  tools, plus workflow instructions for coding agents. Because it is
  MCP, it plugs into dsh the same way it registers with Claude Code
  or Cursor; its auto-setup (`npx rea-agents setup`) targets known
  agents, so dsh likely needs a manual MCP entry in its profile.
- Node alone covers: JavaScript and Electron apps, APK inspection,
  web bundles, firmware extraction. Node 24 is already installed for
  altagent on the ThinkCentre.
- Native binaries need a provider: Ghidra, Hopper, or IDA. None is
  installed on any house machine yet. Ghidra would go on the PC
  (the ThinkCentre's Pentium is too small), and REA's self-installed
  Ghidra route is experimental and read-only per its docs.
- REA inspects only. It does not bypass secure boot, code signing,
  or anti-cheat. Game targets still follow the mod-safety rules.

### adb (Shield and Android)

- The Shield TV MCP server already built and audited on the
  ThinkCentre (adb-tv-mcp, pinned commit) can register in dsh as an
  MCP integration. Its allowlist (no install, uninstall, reboot,
  push, pull, pairing, screen recording) carries over.

### Torrents and media stack: Navigatorr (CHOSEN 2026-11-07)

James's pick: Navigatorr, chosen for what-if coverage later over a
smaller qBittorrent-only server. Researched and checked 2026-11-07;
not installed yet (still the ironing-out phase).

- Navigatorr (github.com/JakeNesler/navigatorr) is an MCP server,
  a single Go binary (or Docker), stdio transport, config at
  ~/.config/navigatorr/config.yaml holding service URLs and API keys.
- It covers the whole *arr family (Sonarr, Radarr, Lidarr, Readarr,
  Chaptarr, Prowlarr, Profilarr, Bazarr, Seerr), Audiobookshelf,
  Transmission, qBittorrent, and SABnzbd. Of James's current stack
  it can drive Prowlarr, qBittorrent, and Audiobookshelf on day one;
  the rest is dormant what-if coverage.
- 16 tools. The power tool is `call_api`: it reads each service's
  OpenAPI spec (fetched from GitHub at startup, then cached) and can
  make authenticated calls to any endpoint, plus dedicated
  qBittorrent, Transmission, and SABnzbd tools.
- Safety defaults line up with the house rules: `allow_destructive`
  defaults to false, which blocks DELETE calls and torrent-delete
  actions. Keep it false. The optional HTTP request queue stays off
  (its `listen` unset) so nothing new listens on the network.
- The bargain to name plainly: with deletes off it is still full
  read and write (add, edit, queue) on every configured service.
  That breadth is why James picked it; the audit pass matters.
- AS BUILT 2026-11-07: audit passed with notes (no telemetry, no
  shell-outs); built from source on the PC at the pinned commit
  (Docker route not needed), plus a one-line house patch: qBittorrent
  5.x answers a good login with HTTP 204, upstream only accepted
  200 + "Ok.", so qbit login always failed on the house qBittorrent
  5.3. Patch source lives on the PC at ~/build-navigatorr-fix.
  Installed on the ThinkCentre for both agents (server and altagent
  copies, configs mode 600), registered in dsh's web profile
  (dump-config verified), and verified live end to end:
  list_services ok (Prowlarr 129 endpoints, Audiobookshelf 46),
  qbit_list_torrents returned the real queue.
- Five has it too (James's ask, 2026-11-07): a house MCP client
  connector (custom.navigatorr, the Shield TV client pattern).
  Five's side is allowlisted to reads plus qbit_add_torrent.
  Correction to the original sketch: pause/resume live inside
  qbit_manage_torrent, the same tool that deletes, so that whole
  tool stays blocked client-side; allow_destructive is false
  server-side as well.
- Downloads still land through the stack's qBittorrent, so the VPN
  and kill switch stay in the path. The dsh-market aria2 download
  plugin (@leisureyu/dsh-smart-dl) is fine for plain files but must
  NOT be used for torrents: it would download outside the VPN.
- Known weak link stays: release-picking judgment. The Dana book
  workflow hand-checks language and edition for this reason; a 9B
  or Flash driver will make those mistakes without a strict skill
  on top.

### Linux and PC control

- Already covered by skills (pc access, pc linux, chrome, stealth
  browser, github routes). Nothing new needed; revisit after the
  first three land.

### TorBox: torbox-mcp (ADDED to the lineup 2026-11-07)

- github.com/kenhendricks00/torbox-mcp, at v3.0.0 (April 2026).
  A local stdio MCP server wrapping the TorBox API with one key
  (TORBOX_API_KEY): account and stats, torrents, usenet, and web
  downloads, plus search through TorBox's official search API.
- Thin wrapper, no downloads of its own; TorBox's cloud does the
  fetching, same as James's current connector use.
- AS BUILT 2026-11-07: audit verdict SAFE pinned; installed on the
  ThinkCentre for both agents (npm ci from the lockfile), registered
  in dsh, and Five has a client connector (custom.torbox-mcp,
  read-side allowlist; 30 tools on the server). ONE open item: the
  raw TORBOX_API_KEY is not on the ThinkCentre (Five's copy lives
  only in the Secure Vault surrogate flow), so calls fail auth
  until James saves the key to a file and Five moves it unread
  into place, the same route as the OpenRouter agent key.

### Real-Debrid: not used (James's call, 2026-11-07)

James sticks with TorBox only; Real-Debrid coverage is out of the
build. (An earlier draft had a combined manager here; scratched.)

## Order of work (proposed)

1. REA as MCP in dsh, Node-only scope first; test on an APK and a
   JS bundle. Ghidra-on-PC is a separate later decision.
2. Shield adb MCP registration (server already exists and is
   audited; lowest risk of the three).
3. Navigatorr for torrents and the media stack: DONE 2026-11-07.
4. torbox-mcp for the TorBox cloud side: DONE 2026-11-07 except
   the API key landing (needs James's one file).
5. Only then look at market plugins, one at a time, source first.

## Stealth browser: Camoufox (added 2026-11-07, James's ask)

- The pick: Camoufox, a Firefox patched at the engine level (no
  injected script for pages to spot; 0% headless detection on the
  standard fingerprint tests). MCP server: mcp-camoufox 0.4.3,
  pinned. Source audit verdict: install with notes (no telemetry,
  no shell-outs; browser binary arrives over HTTPS from GitHub
  with no checksum check, the one accepted gap; a 24h background
  update check and an unverified cookie-addon download both
  disabled by config).
- Runs on James's PC (uv tool run), browser build pinned by the
  package (152.0.4-beta.28), native headless (the virtual mode
  needs Xvfb, which the PC lacks). Profiles under
  /var/home/bazzite/.camoufox-mcp: `five` for Five, `dsh` for the
  backup agent.
- Wired into BOTH agents: Five has a client connector
  (custom.camoufox, upload_file blocked client-side: it reads any
  local file and uploads it into a page), dsh spawns it over SSH
  with its own key (verified end to end 2026-11-07: 27 tools,
  navigation works).
- The older nodriver stealth browser on the PC keeps its job: it
  holds the persistent signed-in profile. Camoufox starts clean.
