# Source identity

- source_kind: `local-git`
- connector role: metadata and commit corroboration. A connector read is not a clone. This run did not clone the target. The checkout was already present.
- path: `/workspace`
- branch: `renaissance/rbm/20261210T090524Z-rbm-grok-build-taur`
- HEAD: `baa890860d7f6b703757e62f9b58b33a7fe82648`
- main: `baa890860d7f6b703757e62f9b58b33a7fe82648`
- origin/main: `baa890860d7f6b703757e62f9b58b33a7fe82648`
- origin/HEAD: same commit
- requested ref: none was supplied apart from the repository. The feature branch resolves to the same commit as `main` and `origin/main`.
- dirty_at_inspection: no. `git -c core.fsmonitor=false status --porcelain=v1` printed no lines and exited 0, before any `.renaissance` files existed.
- tracked files at inspection: 284 (`git ls-files`)
- github_commit_api: same SHA, committer date `2026-10-07T14:36:36Z`

The feature branch had no upstream tracking branch at inspection (`git branch -vv` showed `main` tracking `origin/main`, and the feature branch at the same commit without an upstream).

## What this identity is not

The inventory helper sets `git_ref_verified` to false because that helper does not check git. That field is left as the helper wrote it. Git verification for this gate is the command output above, corroborated by the GitHub commit read.

Research files added after this inspection are not part of the product commit. They are this run's ledger.

## Binding

G1 binds the product bytes to local git commit `baa890860d7f6b703757e62f9b58b33a7fe82648` on a clean tree that matches `origin/main`. Later ledger pages describe that commit. They do not describe uncommitted product edits, because none were made.
