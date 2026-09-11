# Plugins

orbit's plugin system manages optional external tools — CLIs, local services, and AI utilities — that enrich the workflow. Plugins can optionally contribute MCP servers to orbit sessions.

---

## What is a plugin?

A plugin is any external tool with its own install lifecycle. It may:

- Be a standalone CLI (`headroom`, `playwright`)
- Expose MCP servers that orbit injects into sessions when enabled
- Wrap the active AI engine (e.g. `headroom wrap claude`)

**Key distinction from scope-level MCPs:** plugins are global and require no per-project configuration. Tools that need connection strings, API keys, or project-specific paths belong in `mcp.json` at the appropriate scope level (tenant / project / repo), not in plugins.

---

## Available plugins

| Plugin | Category | Capabilities | Description |
|--------|----------|--------------|-------------|
| [aws](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) | infra | CLI | AWS CLI — scope-aware profile isolation per orbit scope, assume-role support, and IAM service account provisioning |
| [azure](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) | infra | MCP | Azure CLI — scope-aware account isolation per orbit scope, Microsoft Graph MCP for infra, and service principal provisioning |
| cargo | build | CLI | Cargo — run Rust build tool subcommands (build, test, check, clippy…) as plan nodes |
| document-generator | productivity | CLI | Document generation pipeline: PDF, HTML, DOCX, XLSX, CSV. PDF via weasyprint (best quality) or wkhtmltopdf (standalone fallback). |
| [ftp](https://github.com/alxspiker/mcp-server-ftp) | dev | CLI | FTP/SFTP server access — browse, upload, download, and manage remote files via MCP |
| [gcloud](https://cloud.google.com/sdk/docs/install) | infra | CLI | Google Cloud SDK — scope-aware GCP project isolation, named configurations per orbit scope, and service account provisioning |
| [graphify](https://crates.io/crates/graphify-rs) | dev | MCP | AI-powered knowledge graph builder — transforms code and docs into queryable semantic graphs with 16 MCP tools |
| [headroom](https://github.com/headroomlabs-ai/headroom) | compression | wrap | Context compression layer — 60–95% fewer tokens for AI agents |
| [hledger](https://github.com/eloircorona/hledger-mcp) | finance | CLI | hledger double-entry accounting — query balances, register, budgets and add transactions to the journal |
| image-generator | productivity | CLI | Image generation pipeline: HTML templates via Chrome headless, or AI (DALL-E 3). Always saves source text alongside the image. |
| [jenkins](https://plugins.jenkins.io/mcp-server/) | dev | CLI | Jenkins CI/CD integration — pipeline status, build triggers, and job management via MCP |
| [jira](https://developer.atlassian.com/cloud/acli/guides/introduction/) | productivity | CLI | Jira integration — Tasks tab in TUI, context injection, and pre-launch issue summary |
| [kubectl](https://kubernetes.io/docs/tasks/tools/) | infra | CLI | kubectl — scope-aware Kubernetes cluster isolation via per-scope kubeconfig files, namespace binding, and service account provisioning |
| [linear](https://linear.app) | productivity | MCP | Linear integration — issue tracking, project management, and AI-assisted workflows via MCP |
| [lucid](https://lucid.co/marketplace/e16391cc/lucid-mcp-server) | productivity | MCP | Lucid integration — search, read, and create Lucid diagrams and boards from AI sessions |
| [m365](https://www.npmjs.com/package/@softeria/ms-365-mcp-server) | productivity | MCP | Microsoft 365 — Mail, Calendar, Teams, OneDrive via Microsoft Graph MCP with per-workspace OAuth |
| make | build | CLI | GNU Make — run Makefile targets as plan nodes |
| [markitdown](https://github.com/microsoft/markitdown) | tools | MCP | Convert PDFs, Office files, images, and URLs to Markdown — enables AI agents to read any document format |
| npm | build | CLI | npm — run npm scripts as plan nodes |
| [playwright](https://github.com/microsoft/playwright-mcp) | browser | MCP | Browser automation — web testing, scraping, and UI interaction for AI agents |
| pytest | test | CLI | pytest — run Python tests as plan nodes |
| [rust-analyzer](https://rust-analyzer.github.io) | lsp | CLI | Rust language server — code intelligence, diagnostics, and refactoring for Rust projects |
| [sonarcloud](https://github.com/SonarSource/sonarqube-mcp-server) | dev | MCP | SonarCloud integration — quality gate, issues, hotspots, coverage, and security analysis |

---

## Commands

### List

```bash
orbit plugins list
```

Shows every plugin with its status:

- `●` installed + MCP active
- `✓` installed (no MCP, or MCP inactive)
- `○` not installed

```
plugins

  ○  headroom   (compression)  Context compression layer — 60–95% fewer tokens  [mcp: inactive]
  ●  playwright (browser)      Browser automation for AI agents                   [mcp: active]

  1/2 installed  ·  1/1 MCP active  ·  orbit plugins install/enable <name>
```

### Install

```bash
orbit plugins install <name>              # interactive method picker if multiple
orbit plugins install <name> --method pip # pick a specific method
orbit plugins install <name> -y           # accept first available method
```

### Enable / Disable

Enable registers the plugin's MCP servers so they are available in every new orbit session:

```bash
orbit plugins enable playwright
# ● playwright enabled
#   MCP registered: playwright
#   Config: ~/.config/orbit/plugins.mcp.json
#   Active in new orbit sessions.

orbit plugins disable playwright
# ✓ playwright disabled — MCP removed: playwright
```

MCP state is persisted in `~/.config/orbit/plugin-state.toml`. The MCP entries live in `~/.config/orbit/plugins.mcp.json` and are loaded as the baseline layer before any scope-level `mcp.json` files.

### Info

```bash
orbit plugins info headroom
```

Shows description, install methods, auth hints, MCP servers, and wrap capabilities.

### Wrap / Unwrap

Some plugins can proxy the active AI engine:

```bash
orbit plugins wrap headroom              # wraps the default engine
orbit plugins wrap headroom --engine claude
orbit plugins unwrap headroom
```

---

## Adding a custom plugin

Drop a `.toml` file into `~/.config/orbit/plugins/` — no rebuild required, available immediately.

To add a built-in plugin to the orbit project, add a `.toml` file to the `plugins/` directory and rebuild.

### Plugin TOML format

```toml
name = "my-tool"
description = "What this tool does"
category = "category-name"
url = "https://example.com"           # optional

[check]
binary = "my-tool"                    # binary to check with `which`

[[install]]
method = "npm"                        # pip | npm | cargo | brew | apt
cmd = ["npm", "install", "-g", "my-tool"]
label = "npm (Node.js)"

[[install]]                           # multiple install methods supported
method = "pip"
cmd = ["pip", "install", "my-tool"]
label = "PyPI (Python)"

[auth]                                # optional
hint = "Run `my-tool auth` or set MY_TOOL_API_KEY"

[[mcp]]                               # optional — repeat for multiple MCP servers
name = "my-tool-mcp"                  # name used in mcpServers config
command = "npx"
args = ["-y", "my-tool-mcp@latest"]
label = "My Tool MCP server"

[wrap]                                # optional — if the tool can proxy an engine
cmd_template = "my-tool wrap {engine}"
unwrap_cmd_template = "my-tool unwrap {engine}"
engines = ["claude", "opencode", "gemini"]
```

Fields:

| Field | Required | Description |
|-------|----------|-------------|
| `name` | yes | Unique identifier, used in all commands |
| `description` | yes | One-line description shown in `list` and `info` |
| `category` | yes | Grouping label (e.g. compression, browser, ai) |
| `url` | no | Link to project page |
| `check.binary` | no | Binary name to detect if installed |
| `install[].method` | yes | Installer type: `pip`, `npm`, `cargo`, `brew`, `apt` |
| `install[].cmd` | yes | Full install command as an array |
| `install[].label` | yes | Human-readable label for the picker |
| `auth.hint` | no | Shown after install |
| `mcp[].name` | no | Key in `mcpServers` |
| `mcp[].command` | no | Binary to run the MCP server |
| `mcp[].args` | no | Arguments |
| `wrap.cmd_template` | no | Template with `{engine}` placeholder |

---

## How plugin MCPs work

When you run `orbit plugins enable <name>`, orbit writes the plugin's MCP entries to `~/.config/orbit/plugins.mcp.json`:

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp@latest"]
    }
  }
}
```

The orbit engine launcher loads this file as the **first** MCP layer, before any workspace or scope-level `mcp.json` files. Any scope-level file can override a plugin MCP by defining a server with the same name.

```
plugins.mcp.json          ← plugin MCPs (baseline)
~/AI/mcp.json             ← global AI root
~/AI/tenants/<T>/mcp.json ← tenant level
...                       ← project / repo (highest priority)
```
