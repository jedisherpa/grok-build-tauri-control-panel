# Ecosystem

## 1. Identity

Public GitHub repository `jedisherpa/grok-build-tauri-control-panel`, default branch `main`, local HEAD `baa890860d7f6b703757e62f9b58b33a7fe82648`, license MIT. Workspace version in `Cargo.toml` is `0.1.13`. Product name in `src-tauri/tauri.conf.json` is `Bomb Code`. The same file's window title is `See Cubed`. Package description in `src-tauri/Cargo.toml` is "Bomb Code — Tauri 2 desktop control panel for Grok Build".

source: GitHub repository object; `Cargo.toml`; `src-tauri/Cargo.toml`; `src-tauri/tauri.conf.json`; `LICENSE`
confidence: observed

## 2. Declared purpose

"Bomb Code is an open-source Tauri 2 desktop control panel for Grok Build — multi-session agent orchestration with ACP-first integration, worktrees, permissions, MCP/skills, memory, scheduler, and crash recovery."

"Requires the Grok Build CLI (`grok`) installed and authenticated. This panel does not ship the Grok binary."

"Goal: Build a complete, production-ready Rust-based Tauri 2 desktop control panel for Grok Build."

"The eight interaction rules are design guidance for this product, not a second app."

"Play cannot send, land, post, buy, message, consent, or change a dose."

source: `README.md`; `docs/plan/README.md`; `docs/plan/see_cubed_play_surface.md`
confidence: observed

## 3. Domain and problem space

The tree is a desktop workspace for running local coding agents against a git project, keeping transcripts, and putting human approval in front of plans and reviewed builds. Around that desk the same tree also holds a spatial "See Cubed" surface, a play loop with one verb, sheet controls on a lattice, a local history library, and a source-linked memory/meaning path (CDISS, Wizard Joe, word shapes). The July plan describes the control panel. The October papers and the window describe the spatial studio as part of this product.

source: `README.md`; `docs/plan/README.md`; `docs/plan/see_cubed_play_surface.md`; `docs/cdiss/CONTRACT.md`; `frontend/index.html`
confidence: observed

## 4. Who it is for

A person at one computer who already has, or can install, the Grok Build CLI and optionally Claude Code and Codex executables. The app is the operator's desk, not a hosted service. Scheduler jobs and reviewed builds are for that same operator. Memory and history read local files. The play surface is an opening for that person and is specified not to perform the desk's consequential actions.

source: `README.md`; `QUICKSTART.md`; `LOCAL_PRIMARY_INTERFACE.md`; `docs/plan/see_cubed_play_surface.md`
confidence: observed

## 5. Runtime and platform

Rust 2021 workspace, Tauri 2, static frontend served as `frontendDist`. Window minimum 960×640. macOS bundle target `app`, minimum macOS 12. Linux build notes live in the README. Backend entry is `src-tauri/src/main.rs` calling `grok_build_control_panel_lib::run`. ACP client speaks JSON-RPC over newline-delimited stdio to `grok agent stdio`. Headless CLI is the scheduler path. SQLite persistence is in-tree via `rusqlite`. Inventory heuristic, not rewritten: Rust 70 files / 30260 lines, JavaScript 48 / 13295, Python 22 / 5932, plus Markdown, JSON, TOML, CSS, Shell, HTML. Snapshot fingerprint `eff8deb2a07a8a3884eb386ca49526ea782c9f49159bfd4d934fa7ee8c334825` is not a git SHA.

source: `Cargo.toml`; `src-tauri/tauri.conf.json`; `src-tauri/src/main.rs`; `crates/grok_acp/src/lib.rs`; `02-inventory.md`
confidence: observed

## 6. Adjacent ecosystem

Direct names in the workspace manifest and README: Tauri 2 and plugins shell, fs, dialog; tokio; rusqlite; serde; the external `grok` binary; MCP servers named filesystem, GitHub, Linear, X, Playwright, custom; backends Grok, Claude Code, Codex. Meaning memory names a local Wizard Joe reference/runtime that is not shipped. Prism GT integration is a document in-tree that says this repo is not yet in that corpus. No `.github` workflow directory was found.

source: `Cargo.toml`; `README.md`; `README.PRISM-GT-INTEGRATION.md`; filesystem walk (no `.github`)
confidence: observed

## 7. Paper trail

- `README.md` — Bomb Code control panel; does not ship `grok`; meaning memory stays local.
- `AGENTS.md` — crate map; plan mode on by default; never default to always-approve; ACP for interactive work.
- `QUICKSTART.md` — first session steps; "Leave Plan mode on (safer)."
- `LOCAL_PRIMARY_INTERFACE.md` — calls the app "Bomb Code 0.1.2" and describes History plus native Grok, Claude, and Codex adapters.
- `docs/plan/README.md` — July 10, 2026 multi-agent build plan for a production-ready panel.
- `docs/plan/multi_phase_build_plan.md` — phases 0–4 of that plan.
- `docs/plan/see_cubed_play_surface.md` — October 7, 2026 play-surface contract; one verb; no consequential actions.
- `docs/plan/quiet_joe.md` — stationary foreground companion; Analyze is the provider call.
- `docs/plan/meaning_memory.md` — integrated meaning memory; prepare is local; Analyze is the provider action.
- `docs/plan/status_and_bomb_animation_ux_plan.md` — July 11, 2026 pixel-bomb status plan; "no implementation in this pass."
- `docs/REVIEWED_BUILD_PLAN.md` — reviewed builds stop for human plan approval and acceptance; no automatic merge.
- `docs/cdiss/CONTRACT.md` — source and structure measures for readings; not a claim of live language accuracy.
- `IMPLEMENTATION_LOG.md` — phase log through an observatory UI note dated 2026-10-07. A search found no `See Cubed`, `studio-play`, or `sheet-surfaces`.
- `README.PRISM-GT-INTEGRATION.md` — "NOT YET integrated" into that documentation corpus.

source: the paths above
confidence: observed

## 8. What we did not read

Cap is 200 inspected files. This walk stayed under that cap and stopped by relevance. Not opened: PDF twins under `docs/`, `docs/grok_build_tauri_multi_agent_plan.zip`, `mcp_server_build_plans.zip`, icon and model binaries, `Cargo.lock` (inventory omission), `.git`, and `frontend/vendor` (inventory omitted the directory as a unit, so `model-viewer.min.js` is not in the JavaScript line count). Middle pages of `IMPLEMENTATION_LOG.md` and most crate bodies were sampled, not read line by line. Open pull-request diffs were not read. No test command was run.

source: inventory omissions; this run's read list
confidence: observed
