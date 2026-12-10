# Context pack

Bounded excerpts for the sanctum seat. Quotes are short. The inventory card is `02-inventory.md`. The ecosystem card is `03-ecosystem.md`.

## README

"Bomb Code is an open-source Tauri 2 desktop control panel for Grok Build — multi-session agent orchestration with ACP-first integration, worktrees, permissions, MCP/skills, memory, scheduler, and crash recovery."

"This panel does not ship the Grok binary."

"Raw histories, indexes, profiles and provider credentials are not shipped in the repository."

source: `README.md`

## Manifests

Workspace version `0.1.13`, edition 2021, license MIT, repository `https://github.com/jedisherpa/grok-build-tauri-control-panel`. Members include `grok_config`, `grok_events`, `grok_cli_wrapper`, `grok_acp`, `grok_control_core`, `grok_worktree`, `grok_permissions`, `grok_extensions`, `grok_mcp`, `grok_memory`, `grok_scheduler`, `grok_persistence`, `grok_diff`, `grok_workflows`, `grok_cdiss`, and `src-tauri`.

`src-tauri/tauri.conf.json`: productName `Bomb Code`, version `0.1.13`, identifier `app.bombcode.desktop`, window title `See Cubed`, frontendDist `../frontend`.

source: `Cargo.toml`; `src-tauri/tauri.conf.json`

## Window

`frontend/index.html` title is `See Cubed`. The sidebar brand is "See Cubed" with mark `C³`. Navigation includes Home, World, Session, History, Builds, MCP, Worktrees, Memory, Scheduler, System. The Builds introduction says: "Preview starts nobody. You approve each plan before any edit, and you accept each result before the next part starts." The plan button is present with `aria-pressed="false"`.

source: `frontend/index.html`

## Play surface and sheets

`frontend/studio-play.js` begins: "Opening play surface. One stored verb, ten-second loops, no consequences." Verbs in code: spin, stretch, drop, paint, hum. `frontend/sheet-surfaces.js` begins: "Sheets held by the lattice." Both scripts are included from `frontend/index.html`. HEAD's commit subject is "Teach See Cubed to queue a numbered build and hang its sheets from the lattice." The Rust diff in that commit is one dry-run note string in `src-tauri/src/builds.rs`. The reviewed-build types already live in `crates/grok_workflows` and `src-tauri/src/builds.rs`.

source: `frontend/studio-play.js`; `frontend/sheet-surfaces.js`; `frontend/index.html`; `git show` of `baa890860d7f6b703757e62f9b58b33a7fe82648`; `crates/grok_workflows/src/lib.rs`

## Approval defaults in code

`GrokConfig::default` sets `always_approve_default: false`, `plan_mode_default: false`, and `approval_mode_default: Some("ask")`. A unit test asserts plan mode default is false. `AGENTS.md` says "Plan mode on by default". `IMPLEMENTATION_LOG.md` phase 0 says `plan_mode_default = true`. Scheduler spawn options in `src-tauri/src/state.rs` set `plan_mode: true` and `always_approve: false`. Reviewed builds set `plan_mode: role != Role::Implementer`. Resume code comments "default: plan on, yolo off" and then assigns `plan_mode.unwrap_or(false)`.

source: `crates/grok_config/src/lib.rs`; `AGENTS.md`; `IMPLEMENTATION_LOG.md`; `src-tauri/src/state.rs`; `src-tauri/src/builds.rs`; `src-tauri/src/commands.rs`

## History and memory papers

`LOCAL_PRIMARY_INTERFACE.md` opens "Bomb Code 0.1.2" and says Claude and Codex "run their own coding engines through pinned ACP adapters, rather than being model providers inside the Grok engine." It also says this adaptation does not implement Cloud World governance, Ratchet, Orchestrator, or War Room.

`docs/cdiss/CONTRACT.md` says the adapter's checks "do not measure live language accuracy, psychometric intent or agreement."

source: `LOCAL_PRIMARY_INTERFACE.md`; `docs/cdiss/CONTRACT.md`

## Install scripts

`scripts/install.sh` builds a macOS `.app` named `Bomb Code.app` and copies it to `/Applications`, and exits if the `grok` CLI is missing. `scripts/run.sh` opens that app or runs `cargo tauri dev`. Neither script was executed.

source: `scripts/install.sh`; `scripts/run.sh`

## Inventory limits

281 regular files included, 4 omissions (`.env.example` by credential-like name, `.git`, `Cargo.lock`, `frontend/vendor`), 0 errors, coverage `complete_with_declared_exclusions`. `.gitignore` was not evaluated by the helper. A separate read of `.env.example` found comments and an empty `XAI_API_KEY` assignment. The body is not copied here.

source: `02-inventory.md`; `.env.example` read, not reproduced
