# Commands

Full reference for all `orbit` commands. Run `orbit <command> --help` for details.

---

## orbit (no args)

Opens the TUI dashboard.

```
[1] Sessions   [2] Launch   [3] System
```

| Tab | Keys |
|-----|------|
| Sessions | `↑↓` navigate · `a/↵` attach · `K` kill · `d` details · `c` clean |
| Launch | `↑↓` fields · `←→` engine · `Space` toggle tmux · `↵` launch |
| System | `↑↓` MCP nav · `a` add · `x` remove · `s` daemon toggle |

Press `?` for the full keybindings list.

---

## orbit setup

First-time configuration. Creates `~/.config/orbit/config.toml`, installs the binary, and walks you through installing AI engines and plugins.

```bash
orbit setup                   # interactive
orbit setup -y                # accept all defaults
orbit setup --no-install      # skip engine install step
orbit setup --no-plugins      # skip plugin install step
```

---

## orbit launch

Launch an AI session. Arguments are positional and optional — omit from the right to broaden scope.

```bash
orbit launch                                        # global mode
orbit launch .                                      # auto-detect scope from cwd
orbit launch WORKSPACE                              # workspace only
orbit launch WORKSPACE TENANT                       # + tenant
orbit launch WORKSPACE TENANT PROJECT               # + project
orbit launch WORKSPACE TENANT PROJECT REPO          # full scope

orbit launch WORKSPACE TENANT --engine claude       # pick engine
orbit launch WORKSPACE TENANT --no-tmux             # skip tmux
orbit launch WORKSPACE TENANT PROJECT REPO --dry-run  # preview without launching
```

orbit resolves context in this order: global AI root → workspace → tenant → project → repository. Each layer adds MCP servers and instructions.

---

## orbit plugins

Manage optional tools that extend orbit sessions.

```bash
orbit plugins list                        # all plugins + install/MCP status
orbit plugins install <name>              # install a plugin
orbit plugins install <name> --method npm # pick install method
orbit plugins enable <name>               # activate MCP servers in all sessions
orbit plugins disable <name>              # deactivate MCP servers
orbit plugins info <name>                 # full details
orbit plugins wrap <name>                 # wrap active engine (if supported)
orbit plugins unwrap <name>               # undo wrap
```

See [[Plugins]] for the full guide.

---

## orbit config

Read and write config values without re-running `orbit setup`.

```bash
orbit config list                          # show all values
orbit config get engine.default            # print one value
orbit config set engine.default claude     # change a value
orbit config set engine.default_tenant work
orbit config set workspace.ai_root ~/AI
orbit config set install.dir ~/.local/bin
orbit config edit                          # open in $EDITOR
```

Valid keys: `engine.default`, `engine.default_tenant`, `workspace.ai_root`, `install.dir`.
Valid engines: `opencode`, `gemini`, `claude`.

---

## orbit doctor

Checks the environment and prints a status report.

```
orbit doctor

engines
  ✓  opencode
  ✗  gemini  — not found in PATH
      install: npm install -g @google/gemini-cli
  ✓  claude

dependencies
  ✓  tmux
  ✓  node

plugins
  ✓  headroom  [mcp: inactive — orbit plugins enable headroom]
  ○  playwright  — not installed

workspace
  ✓  AI root (git)   /home/user/AI

config
  file                    ~/.config/orbit/config.toml
  engine.default          opencode
  ...

daemon
  ✗  daemon — not running

binary
  ✓  orbit binary /home/user/.local/bin/orbit
```

---

## orbit snapshot

Syncs the context file an engine generates (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`) into the governance repo at the correct scope layer.

```bash
orbit snapshot                          # auto-detect file + scope from cwd
orbit snapshot --file path/to/file.md   # explicit source
orbit snapshot --stdin                  # read from stdin
orbit snapshot --dry-run                # show source and destination
orbit snapshot --output /path/to/dest   # override destination
```

| Scope | Destination |
|-------|-------------|
| Repository | `~/AI/tenants/<T>/projects/<P>/repositories/<R>/source-of-truth/context.md` |
| Project | `~/AI/tenants/<T>/projects/<P>/source-of-truth/context.md` |
| Tenant | `~/AI/tenants/<T>/source-of-truth/context.md` |

---

## orbit session

Manage active tmux sessions.

```bash
orbit session list              # list all tracked sessions
orbit session attach [id]       # attach (defaults to most recent)
orbit session kill <id>         # send SIGTERM
orbit session kill <id> --force # send SIGKILL
orbit session clean             # remove files for dead sessions
```

---

## orbit daemon

Background process that manages session state via a Unix socket (`~/.local/share/orbit/orbit.sock`).

```bash
orbit daemon start   # start in background
orbit daemon stop    # graceful shutdown
orbit daemon status  # uptime, session count, PID
```

`orbit launch` starts the daemon automatically if needed.

---

## orbit init

Set up the AI root (governance repository).

```bash
orbit init <git-url>    # clone a governance repo as ~/AI
orbit init --scaffold   # create ~/AI as a local-only directory (no git)
```

---

## orbit ls

Browse the workspace hierarchy.

```bash
orbit ls                          # list workspaces
orbit ls WORKSPACE                # list tenants
orbit ls WORKSPACE TENANT         # list projects
orbit ls WORKSPACE TENANT PROJECT # list repositories
```

---

## Channels

Each channel is a separate binary with an isolated home (`~/.orbit`, `~/.orbit-canary`, `~/.orbit-dev`) — its own daemon, keychain, and sessions. Run the channel's binary; there is no runtime mode switch.

```bash
orbit                    # stable      -> ~/.orbit
orbit-canary             # canary      -> ~/.orbit-canary
dev-orbit                # dev (local) -> ~/.orbit-dev
```

Install from the repo with `make install` (stable), `make canary-install`, or `make dev-install`.

---

## orbit update

Self-update to the latest release. Respects the active mode (skips in `dev`, targets pre-releases in `beta`).

```bash
orbit update
orbit update --force   # reinstall even if already on latest
```

---

## orbit completions

Print shell completion script.

```bash
orbit completions bash   >> ~/.bashrc
orbit completions zsh    >> ~/.zshrc
orbit completions fish   > ~/.config/fish/completions/orbit.fish
```
