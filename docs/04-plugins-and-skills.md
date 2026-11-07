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

### Torrents

- Sane route is the house stack, not a raw client: qBittorrent in
  Dana's audiobook stack already sits behind the Gluetun VPN with a
  kill switch. A skill teaches the agent that stack (Prowlarr for
  search, qBittorrent API for queueing), or an MCP wrapper does the
  same as tools.
- Known weak link: release-picking judgment. The Dana book workflow
  hand-checks language and edition for this reason; a 9B or Flash
  driver will make those mistakes without a strict skill.

### Linux and PC control

- Already covered by skills (pc access, pc linux, chrome, stealth
  browser, github routes). Nothing new needed; revisit after the
  first three land.

## Order of work (proposed)

1. REA as MCP in dsh, Node-only scope first; test on an APK and a
   JS bundle. Ghidra-on-PC is a separate later decision.
2. Shield adb MCP registration (server already exists and is
   audited; lowest risk of the three).
3. Torrent skill against the existing VPN stack.
4. Only then look at market plugins, one at a time, source first.
