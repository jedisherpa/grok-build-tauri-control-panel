# Evidence index — 20261210T091053895788Z-grok-build-tauri-control-panel-8245e631

| id | claim | label | source | notes |
| --- | --- | --- | --- | --- |
| E-001 | Public repo, default branch main, Bomb Code description, MIT | SUPPORTED | GitHub repository object, 2026-12-10 | preflight |
| E-002 | Product commit baa890860d7f6b703757e62f9b58b33a7fe82648 matches origin/main and was clean before the ledger | SUPPORTED | git rev-parse, status, commits API | `01-source.md` |
| E-003 | Inventory 281 files, 4 omissions, 0 errors, exit 0 | SUPPORTED | `02-inventory.md` | fingerprint is not a git SHA |
| E-004 | README purpose is a local Tauri control panel that does not ship grok | SUPPORTED | `README.md` | |
| E-005 | Window title and sidebar say See Cubed; productName says Bomb Code | SUPPORTED | `src-tauri/tauri.conf.json`, `frontend/index.html` | CONTRADICTION of names is the pair |
| E-006 | Names are one disagreement, not two products, in the play-surface paper | SUPPORTED | `docs/plan/see_cubed_play_surface.md` "not a second app" | the same paper also says do not commit |
| E-007 | Play files are on main despite that lane note | SUPPORTED | git log contains studio-play.js at HEAD | paper is a dated instruction |
| E-008 | AGENTS.md says plan mode on by default | SUPPORTED | `AGENTS.md` | |
| E-009 | GrokConfig default plan_mode_default is false; test asserts it; approval default ask; always-approve false | SUPPORTED | `crates/grok_config/src/lib.rs` | disagrees with E-008 |
| E-010 | Phase-0 log claims plan_mode_default = true | SUPPORTED | `IMPLEMENTATION_LOG.md` | disagrees with E-009 |
| E-011 | Composer plan button markup starts unpressed | SUPPORTED | `frontend/index.html` | live UI NOT_TESTED |
| E-012 | Scheduler sets plan_mode true; non-implementer builds set plan mode | SUPPORTED | `src-tauri/src/state.rs`, `src-tauri/src/builds.rs` | special paths, not the config default |
| E-013 | Implementation log has no See Cubed, studio-play, or sheet-surfaces text | SUPPORTED | search of `IMPLEMENTATION_LOG.md` | |
| E-014 | Builds page says preview starts nobody and approval precedes edits | SUPPORTED | `frontend/index.html` | behavior NOT_TESTED |
| E-015 | Reviewed builds stop at human review | SUPPORTED | `crates/grok_workflows/src/lib.rs` | |
| E-016 | Play loop is one verb and states no consequences | SUPPORTED | `frontend/studio-play.js`; play-surface paper | UI NOT_TESTED |
| E-017 | LOCAL_PRIMARY says Bomb Code 0.1.2; Cargo.toml says 0.1.13 | CONTRADICTED | those two files | version prose drift |
| E-018 | No `.github` workflow directory in the walked tree | SUPPORTED | glob and inventory | absence |
| E-019 | Rust and frontend tests pass on this commit | NOT_TESTED | tests exist as files; no test command ran | log claims are earlier documents |
| E-020 | App installs and opens | NOT_TESTED | `scripts/install.sh` not executed | |
| E-021 | Eight sampled draft PR heads are ancestors of HEAD; eleven are not | SUPPORTED | gh pulls list plus git merge-base | diffs not read |
| E-022 | Draft PR 25 opened for this research branch | SUPPORTED | create-pr tool result | `10-publish.md` |
| E-023 | Purpose-test sentence | Inference | `12-aim.md` | after the walk, not a runtime result |
| E-024 | Next work is name, default, and a fresh test run | Inference | canon gap | priority, not a user study |
| E-025 | `.env.example` holds a populated API key | CONTRADICTED | inventory omitted it by name; separate read saw an empty assignment | body not copied |
