# Workspace Structure

orbit organises AI context across four scope levels. Each level can have its own instructions, agent definitions, and MCP servers — all merged together at launch time.

---

## Directory layout

```
~/ (home)
├── AI/                                     ← global AI root (always loaded)
│   ├── mcp.json                            # workspace-wide MCP servers
│   ├── orbit.toml                          # workspace configuration
│   └── tenants/
│       └── <TENANT>/                       ← tenant scope
│           ├── mcp.json
│           ├── source-of-truth/            # tenant instructions & agents
│           └── projects/
│               └── <PROJECT>/              ← project scope
│                   ├── source-of-truth/
│                   └── repositories/
│                       └── <REPO>/         ← repository scope
│                           └── source-of-truth/
│
└── <WORKSPACE>/                            ← workspace root (code lives here)
    ├── AI/                                 # workspace AI context (optional)
    │   └── tenants/
    │       └── <TENANT>/
    └── <TENANT>/
        └── <PROJECT>/
            └── <REPO>/                     ← actual code repository
```

---

## The two roots

| Root | Path | Purpose |
|------|------|---------|
| **Global AI root** | `~/AI` | Always loaded. Governance repo with shared context, global MCP servers, agent definitions. |
| **Workspace root** | `~/<WORKSPACE>` | A working area. Each workspace has its own tenants, projects, and repos. |

`~/AI` loads for every session regardless of workspace. It provides the global baseline.

---

## MCP merge order

MCP servers are merged from lowest to highest priority. Higher layers override servers with the same name:

```
~/.config/orbit/plugins.mcp.json   ← enabled plugins (baseline)
~/AI/mcp.json                       ← global AI root
~/AI/tenants/<T>/mcp.json           ← tenant (shared)
~/AI/tenants/<T>/projects/<P>/mcp.json
~/AI/tenants/<T>/projects/<P>/repositories/<R>/mcp.json
<WORKSPACE>/AI/tenants/<T>/mcp.json ← workspace-local overrides
... (same hierarchy, local wins over shared)
```

---

## Context load order

When you run `orbit launch WORKSPACE TENANT PROJECT REPO`, orbit:

1. Loads `~/AI` as global context
2. Merges workspace → tenant → project → repository layers
3. Assembles all MCP servers in priority order
4. Writes a single engine config file
5. Launches the engine inside a named tmux session

---

## orbit launch scope levels

All arguments are positional and optional:

```bash
orbit launch                                    # global mode
orbit launch .                                  # auto-detect from cwd
orbit launch WORKSPACE                          # workspace only
orbit launch WORKSPACE TENANT                   # + tenant
orbit launch WORKSPACE TENANT PROJECT           # + project
orbit launch WORKSPACE TENANT PROJECT REPO      # full scope
```

Auto-detection (`orbit launch .`) walks ancestor directories to find the workspace root, then maps path segments to tenant / project / repository.

---

## Setup commands

```bash
orbit init <git-url>    # clone a governance repo as ~/AI
orbit init --scaffold   # create ~/AI without git (local only)
```

orbit does not auto-create workspace directories. You set them up once using your governance repo or manually.

---

## Config file

`~/.config/orbit/config.toml`:

```toml
[workspace]
ai_root = "~/AI"

[engine]
default = "opencode"
default_tenant = "work"

[install]
dir = "~/.local/bin"
```

Edit values with `orbit config set <key> <value>` or `orbit config edit`.
