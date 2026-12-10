# Seat

One sanctum seat. No second agent. Packets used: `02-inventory.md`, `03-ecosystem.md`, `03-context-pack.md`. Verification reads were limited to lines those packets cite.

## Q1 Purpose

What is the core purpose this piece of software is built to achieve?

The tree is a Tauri desktop app whose README, crate map, and command surface exist to let one person run native coding agents (Grok through ACP, plus Claude Code and Codex adapters) against a git project on their own machine, with transcripts, worktrees, MCP attachments, memory, a scheduler, and a reviewed-build queue that waits for that person. The window they would actually open is titled See Cubed and includes a play surface whose own contract says it cannot send, land, post, buy, message, or consent. Those are one product in the October play-surface paper ("not a second app"), and two names in the files: Bomb Code on the bundle and license, See Cubed on the window. The July plan's "production-ready" sentence is the author's goal. This run did not execute the app, so that sentence is not evidence that the goal is already met.

Purpose test: a stranger can ask whether the software helps a person start, see, and consciously accept agent work on a project they chose.

## Q2 Finished state

What would this repository's software stack work like in its finished state?

The same app, installed locally, opened to a desk the person recognizes by one name. They pick a project folder. A session talks to the coding engine they selected. Plan, ask, and yolo are visible, and the stance that is selected matches the stance the project decided is the default. Preview of a numbered build starts no agent. Each plan waits for approval, and each result waits for acceptance, before the next part runs. History and memory stay on the machine. The opening play loop still does only its one verb and still cannot perform those desk actions. Missing external pieces stay outside the repo: the `grok` binary, provider login, and the private Wizard Joe corpus the README says are not shipped. Finished does not mean a different architecture.

## Q3 Gap

What is the gap between where we are now and that finished state?

Missing polish and missing agreement, more than a missing application. The application code is present: workspace crates, Tauri host, frontend, tests in the tree, install scripts. What is not agreed:

The door has two names. `productName` is Bomb Code and the window title is See Cubed (`src-tauri/tauri.conf.json`). `LOCAL_PRIMARY_INTERFACE.md` still says Bomb Code 0.1.2 while `Cargo.toml` says 0.1.13.

The house rule and the config default disagree. `AGENTS.md` and the phase-0 log say plan mode defaults on. `GrokConfig::default` sets `plan_mode_default` to false and `approval_mode_default` to ask, and a unit test locks the false plan default. The composer markup starts with the plan button unpressed. Scheduler jobs and non-implementer build roles do set plan mode. Interactive default and those special paths are not the same switch.

The log does not mention the room the latest commit built. `IMPLEMENTATION_LOG.md` has no See Cubed, studio-play, or sheet-surfaces text, while those files are on HEAD. Test-pass paragraphs in that log are claims about earlier work. This run did not run `cargo test` or the frontend tests. Presence of `#[test]` attributes and `frontend/*.test.mjs` is not a passing run.

`docs/plan/see_cubed_play_surface.md` says "Do not commit and do not push" for a named lane. The play files are committed on `main`. That paper is a dated work instruction, not a description of the current commit.

There is no `.github` workflow directory in the tree. Install is a local script aimed at `/Applications/Bomb Code.app`. Whether that script succeeds on a Mac was not tested. Linux notes exist in the README and were not followed.

Open draft pull requests remain on GitHub. Some of their head commits are already ancestors of HEAD. Others are not, even when the title resembles a commit already in history. That list was not diffed.

Inference: the smallest completion gap is identity, the approval default, and a fresh test run of this commit. That is an inference about priority, not a measured user study.

## Q4 Child sequence

What would a child with no context need to see and or hear first, then second, then third, in order to understand what this is for?

### First

- See: A computer window named See Cubed, with a spinning shape and a list that says Home, World, and Session.
- Hear: This is a desk on your computer for working with helpers that can write code.

### Second

- See: A Builds page whose first sentence says a preview starts nobody, and that you approve a plan before any edit.
- Hear: The helpers do not change the project until you look at the plan and later look at what they did.

### Third

- See: A big single word such as Spin on the play surface, and other rooms named History and Memory.
- Hear: The spinning part is only a way in. It does not send messages or accept the work. The conversation and the memory are the job.

## Evidence

- `README.md` — Bomb Code control panel; does not ship the Grok binary.
- `src-tauri/tauri.conf.json` — productName Bomb Code; window title See Cubed.
- `frontend/index.html` — See Cubed brand; Builds copy about preview and approval; plan button `aria-pressed="false"`.
- `crates/grok_config/src/lib.rs` — `plan_mode_default: false`; `always_approve_default: false`; test asserts plan default is false.
- `AGENTS.md` — "Plan mode on by default".
- `IMPLEMENTATION_LOG.md` — phase 0 claims `plan_mode_default = true`; no See Cubed string.
- `docs/plan/see_cubed_play_surface.md` — play cannot send, land, post, buy, message, or consent; also says do not commit.
- `frontend/studio-play.js` — one verb, ten-second loops, no consequences.
- `crates/grok_workflows/src/lib.rs` — "Reviewed builds stop at human review."
- `02-inventory.md` — 281 files, coverage complete with declared exclusions, Rust and JavaScript as the large code families.
- GitHub commit `baa890860d7f6b703757e62f9b58b33a7fe82648` — subject names See Cubed, a numbered build queue, and sheets. The Rust hunk in that commit is a dry-run sentence.

## Inferences

- The play surface is a front door, not a second product. Inference from the play-surface paper's "not a second app" plus scripts included by `index.html`. Confirm by running the installed app and watching Home leave play and restore the composer. NOT_TESTED.
- Completing this system is reconciliation and verification of what is already here, not a replacement stack. Inference from the crate map matching the README's feature list. A user study was not done.
- Open pull requests that are not ancestors of HEAD may still hold unique patches. Inference from titles that resemble landed subjects while SHAs differ. Confirm by reading diffs. Not done.

## What I did not read

PDF and zip bodies, icon binaries, `frontend/vendor`, `Cargo.lock`, most of each large source file, open pull-request diffs, and the middle of `IMPLEMENTATION_LOG.md`. No cargo test, no frontend test, no Tauri launch, no browser pass.
