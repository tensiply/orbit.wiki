# Release v0.25.0

### Added

- **Pipeline tracking per scope** — `orbit pipelines [status|list]` queries CI/CD pipelines configured in `orbit.json` at any scope level. Supports GitHub Actions and Jenkins. Auth via orbit keychain (`token_secret: "keychain://KEY"`). Pipelines cascade through the scope hierarchy (workspace → tenant → project → repo).
- **Engine commands** — `/orbit-pipeline-status` to query and summarize pipeline status; `/orbit-pipeline-add` interactive wizard to configure a pipeline in `orbit.json`.

### Changed

- **Channel-scoped process & session names** — The CLI names its process `orbit{,-canary,-dev}` and the daemon `orbitd{,-canary,-dev}` via `/proc/self/comm`, and tmux session names/titles carry the channel (`eloir-orbit-canary-claude-…`, `[claude·CANARY]`) so channels never collide or reattach across each other.
- **`orbit desktop`** — Launches the desktop app for the running channel (`orbit-desktop` / `canary-orbit-desktop` / `dev-orbit-desktop`) instead of only dev-vs-stable.

### Removed

- **`orbit mode` command** — Channel switching via a single mutable `orbit` binary is gone. Each channel is now a separate binary with a fully isolated home (`orbit` → `~/.orbit`, `orbit-canary` → `~/.orbit-canary`, `dev-orbit` → `~/.orbit-dev`), so you run the channel binary directly instead of flipping a mode. The stable binary now always tracks stable releases; `orbit update` and auto-update resolve each binary's own channel.

### Fixed

- **hooks**: install scripts now write to `$ORBIT_HOME/hooks` instead of `~/.claude/hooks` — fixes hook deployment on non-default channels.
