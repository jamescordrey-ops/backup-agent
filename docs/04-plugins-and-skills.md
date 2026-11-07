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
- Setup sketch when James says go: source audit first, pin the
  commit, build on the PC (Go) or run its Docker image on the
  ThinkCentre, config pointing at the existing stack services
  (Prowlarr, qBittorrent behind the Gluetun VPN, Audiobookshelf),
  register as an MCP integration in dsh's web profile, then test
  list and add on one harmless torrent before calling it done.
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
  fetching, same as James's current connector use. Audit and pin
  before install, like everything else here.

### Real-Debrid: debrid-client (ADDED to the lineup 2026-11-07)

- No thin standalone Real-Debrid MCP turned up in research
  (2026-11-07). The route in is github.com/NathanBhanji/debrid-client:
  a self-hosted debrid download manager (Go, single binary) with an
  MCP server built in. Providers: TorBox and Real-Debrid (RD via the
  private API token from the RD control panel; OAuth refresh not
  supported yet).
- It is heavier than a wrapper: it fetches through the provider and
  downloads finished files to local disk itself, with its own HTTP
  API and CLI. That overlaps torbox-mcp on the TorBox side; the
  reason to run it is Real-Debrid coverage. Decide at install time
  whether RD alone justifies the extra moving part, or whether RD
  stays API-by-skill with Five's existing connector as the pattern.
- AIOStreams: no MCP exists for it and little for one to do. Search
  plus firing a stream at the Shield already runs through the skill
  and the secret URL; Shield control has the adb MCP.

## Order of work (proposed)

1. REA as MCP in dsh, Node-only scope first; test on an APK and a
   JS bundle. Ghidra-on-PC is a separate later decision.
2. Shield adb MCP registration (server already exists and is
   audited; lowest risk of the three).
3. Navigatorr for torrents and the media stack (chosen 2026-11-07;
   audit, pin, configure against the existing VPN stack).
4. torbox-mcp for the TorBox cloud side.
5. debrid-client for Real-Debrid, if James still wants it after
   seeing the weight note above.
6. Only then look at market plugins, one at a time, source first.
