# Canon — jedisherpa/grok-build-tauri-control-panel @ baa890860d7f6b703757e62f9b58b33a7fe82648

## Purpose

This repository is the local desktop desk for native coding agents. A person points it at a git project, talks to Grok through ACP or to Claude Code or Codex through their own adapters, and keeps the transcript, worktrees, MCP attachments, memory, scheduler, and reviewed builds on that machine. The window is branded See Cubed. The bundle, license, and README still say Bomb Code. The October play-surface paper says the play rules are guidance for this product, not a second app, and that play cannot send or accept work. The July plan's hope of a finished production panel is a paper claim. This run did not launch the app.

A stranger can test the purpose with one sentence: the software is for starting, seeing, and consciously accepting agent work on a project the person chose.

## Finished state

The same installed app, with one name on the door and the bundle. The person picks a folder. The approval stance they see is the stance the project decided, and the docs say that same stance. A numbered build preview starts nobody. Each plan is approved before edits, and each result is accepted before the next part. History and meaning memory stay local. The play corner still offers one verb and still cannot send, land, or consent. The `grok` binary, logins, and private Wizard Joe data remain outside the repository, because the README says they are not shipped.

## Gap

The app is in the tree. The gap is agreement and fresh proof.

Names disagree: Bomb Code in `src-tauri/tauri.conf.json` `productName`, `README.md`, and `scripts/install.sh`; See Cubed in the window title and `frontend/index.html`. `LOCAL_PRIMARY_INTERFACE.md` says Bomb Code 0.1.2; `Cargo.toml` says 0.1.13. Grade: CONTRADICTED across those files.

Plan-mode default disagrees. `AGENTS.md` says plan mode on by default. `IMPLEMENTATION_LOG.md` phase 0 says `plan_mode_default = true`. `crates/grok_config/src/lib.rs` defaults it to false, defaults approval to ask, and tests the false value. `frontend/index.html` starts the plan button unpressed. Scheduler jobs and non-implementer build roles set plan mode true in their own spawn options. Grade: CONTRADICTED between the house rule and the config default. Runtime click-path: NOT_TESTED.

`IMPLEMENTATION_LOG.md` does not mention See Cubed, studio-play, or sheet-surfaces, which are on this commit. Grade: SUPPORTED absence. Its test-pass stories do not cover this run. Grade: NOT_TESTED for HEAD.

`docs/plan/see_cubed_play_surface.md` tells one lane not to commit. The files are on `main`. Grade: the paper and the commit disagree; the paper is a dated instruction, not the current tree.

No `.github` workflows were in the walk. Grade: SUPPORTED absence. Install and tests: NOT_TESTED.

Inference: the next useful work is to choose the name, choose the interactive default, and run the tests that already exist. That priority is not a user study.

## Child sequence

### First

- See: A window named See Cubed with a spinning shape and the words Home, World, and Session.
- Hear: This is a desk on your computer for helpers that can write code.

### Second

- See: The Builds page saying a preview starts nobody and that you approve each plan before any edit.
- Hear: The helpers wait until you have looked.

### Third

- See: One big word such as Spin, plus rooms named History and Memory.
- Hear: The spinning part is a way in. It does not send or accept the work.

## Evidence

- `README.md` — control panel; does not ship `grok`; local meaning memory.
- `src-tauri/tauri.conf.json` — Bomb Code product, See Cubed window, version 0.1.13.
- `frontend/index.html` — See Cubed; Builds approval copy; plan button unpressed in markup.
- `crates/grok_config/src/lib.rs` — plan default false; always-approve default false; ask as approval default.
- `crates/grok_workflows/src/lib.rs` — reviewed builds stop at human review.
- `frontend/studio-play.js` — one verb, no consequences.
- `docs/plan/see_cubed_play_surface.md` — not a second app; play cannot send or consent; lane told not to commit.
- `02-inventory.md` — 281 included files; fingerprint `eff8deb2a07a8a3884eb386ca49526ea782c9f49159bfd4d934fa7ee8c334825` is not the git SHA.
- `IMPLEMENTATION_LOG.md` — no See Cubed / studio-play / sheet-surfaces match.

## Inferences

- Play is the front door of this desk, not another product. Confirm by launching and leaving play through Home. NOT_TESTED.
- Several open draft pull requests may be stale and several may still differ from `main`. Confirm by diff. Not done.
- "Production-ready" in the July plan is not established by this reading. Confirm with a test run and a human who uses the installed app.

## What we did not read

Binary plans and PDFs, vendor minified script, lockfile, most function bodies, pull-request diffs. No tests, no installer, no UI session.

## Next ring

- Full mode only when requested and separate execution is available. This run is sanctum. Four council papers were not written.
- Language experts only after G5 and an explicit commission. None were commissioned.
- Publish only the explicitly authorized mode and content; never merge or write to default. Authorized mode is a draft pull request of this ledger on the named feature branch.
