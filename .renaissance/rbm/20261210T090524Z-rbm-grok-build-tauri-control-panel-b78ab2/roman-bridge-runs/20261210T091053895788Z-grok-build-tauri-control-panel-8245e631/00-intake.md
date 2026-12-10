# Intake

- dispatch_run_id: `20261210T090524Z-rbm-grok-build-tauri-control-panel-b78ab2`
- ledger_run_id: `20261210T091053895788Z-grok-build-tauri-control-panel-8245e631`
- target: `jedisherpa/grok-build-tauri-control-panel`
- normalized_github: owner `jedisherpa`, repo `grok-build-tauri-control-panel`, url `https://github.com/jedisherpa/grok-build-tauri-control-panel`
- local_checkout: `/workspace` (normalizer kind `local`; access_verified false until G1)
- requested_ref: none supplied as a separate branch, tag, or SHA. The dispatch names this repository and the research branch below.
- scope: repository root
- mode: `sanctum` (skill default). Full council was not requested.
- publish: `pr-branch`
- publish_consent: yes, bounded by the stage dispatch: research documents only, on feature branch `renaissance/rbm/20261210T090524Z-rbm-grok-build-taur`, draft pull request, no merge
- skill: roman-bridge-method-bot 1.1.0 from `jedisherpa/renaissance-skills` commit `a95caa25570067ee5220822680ec3cabfb48aade` (dispatch short ref `a95caa2`). Skill tree object read for this skill: `c101e2f695de230e291c3f4e3b4f29e741d855ab`. Dispatch digest prefix `sha256:9964141ec030` was not recomputed here.
- retrieval_time_utc: `2026-12-10T09:10:53Z` for ledger init. GitHub repository metadata was read earlier in the same session on 2026-12-10.

## Authority

Research only. No product source, package manifest, or CI file is edited. No repository script, test suite, installer, or UI was run. Humans attest. This agent does not ratify.

## Deviations from the skill defaults (disclosed)

1. The dispatch requires deliverables inside the researched tree at `.renaissance/rbm/20261210T090524Z-rbm-grok-build-tauri-control-panel-b78ab2/`. The inventory helper refuses an output directory inside the source tree, so inventory was written to `/tmp/rbm-inv` and then copied into this ledger with `ledger.py add`.
2. Skill default publish is `no`. The dispatch explicitly requests a draft pull request of these research documents. That is the only publication. It is not a merge and not a change to `main`.
3. Anonymous `git clone` of `renaissance-skills` returned 404. Skill files were read through the authenticated GitHub connector and the helper scripts were executed from a `/tmp` copy. The legacy clone helper was not used.
4. Full mode, language experts, and four separate finished-picture letters were not requested and were not invented.
