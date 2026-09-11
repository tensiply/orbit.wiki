# orbit

A CLI launcher for AI coding assistants with multi-tenant workspace management, session tracking, MCP server configuration, and a plugin system.

**Engines supported:** opencode · Gemini CLI · Claude Code — [Releases](https://github.com/tensiply/orbit/releases) · [Changelog](https://github.com/tensiply/orbit/blob/main/CHANGELOG.md)

---

## Install

Assets are named `orbit-stable-<version>-<os>-<arch>`; resolve the latest from the API:

```bash
# Linux (x86_64) — swap the suffix for -linux-aarch64 / -macos-aarch64 / -macos-x86_64
curl -fsSL "$(curl -fsSL https://api.github.com/repos/tensiply/orbit/releases/latest \
  | grep -o '"browser_download_url": *"[^"]*orbit-stable-[^"]*-linux-x86_64"' | cut -d'"' -f4)" \
  -o ~/.local/bin/orbit && chmod +x ~/.local/bin/orbit
```

Then run once:

```bash
orbit setup
```

---

## Quick start

```bash
orbit                          # open TUI dashboard
orbit launch .                 # auto-detect scope from current directory
orbit launch WORKSPACE TENANT  # launch with explicit scope
orbit doctor                   # check engines, dependencies, plugins
orbit plugins list             # see available plugins
```

---

## Pages

| Page | What's inside |
|------|---------------|
| [Commands](Commands) | All CLI commands with flags and examples |
| [Plugins](Plugins) | Plugin system: install, enable, disable, create |
| [Workspace](Workspace) | Workspace structure, scopes, and MCP layers |

---

## Releases

| Version | Date |
|---------|------|
| [v0.25.0](Release-v0.25.0) | 2026-09-11 |
| [v0.24.0](Release-v0.24.0) | 2026-09-08 |
| [v0.23.0](Release-v0.23.0) | 2026-09-04 |
| [v0.22.0](Release-v0.22.0) | 2026-09-04 |
| [v0.21.0](Release-v0.21.0) | 2026-09-03 |
| [v0.20.0](Release-v0.20.0) | 2026-08-14 |
| [v0.19.0](Release-v0.19.0) | 2026-08-07 |
| [v0.18.0](Release-v0.18.0) | 2026-07-28 |
| [v0.17.0](Release-v0.17.0) | 2026-07-25 |
| [v0.16.0](Release-v0.16.0) | 2026-07-23 |
| [v0.11.2](Release-v0.11.2) | 2026-07-15 |
| [v0.11.1](Release-v0.11.1) | 2026-07-14 |
| [v0.11.0](Release-v0.11.0) | 2026-07-14 |
| [v0.10.5](Release-v0.10.5) | 2026-07-06 |
| [v0.10.4](Release-v0.10.4) | 2026-07-05 |
| [v0.10.3](Release-v0.10.3) | 2026-07-05 |
| [v0.10.2](Release-v0.10.2) | 2026-07-05 |
| [v0.9.0](Release-v0.9.0) | 2026-07-01 |
| [v0.8.0](Release-v0.8.0) | 2026-07-01 |
| [v0.7.0](Release-v0.7.0) | 2026-06-30 |
| [v0.6.0](Release-v0.6.0) | 2026-06-30 |
| [v0.5.0](Release-v0.5.0) | 2026-06-30 |
| [v0.4.1](Release-v0.4.1) | 2026-06-29 |
| [v0.3.0](Release-v0.3.0) | 2026-06-29 |
| [v0.2.0](Release-v0.2.0) | 2026-06-28 |
| [v0.1.0](Release-v0.1.0) | 2026-06-27 |
