# Preflight

Retrieved with the authenticated GitHub connector (`get_repository`) and a follow-up public commit read. No token was pasted into chat or into this ledger. Remote URLs that contain credentials are not recorded.

| Field | Value |
| --- | --- |
| full_name | jedisherpa/grok-build-tauri-control-panel |
| visibility | public |
| private | false |
| default_branch | main |
| description | Bomb Code — open-source Tauri 2 ACP control panel for Grok Build (MIT) |
| license | MIT (`spdx_id` MIT) |
| primary_language | Rust |
| topics | acp, desktop, grok, mit-license, rust, tauri |
| created_at | 2026-07-11T01:56:07Z |
| pushed_at | 2026-10-08T01:16:40Z |
| open_issues_count | 19 |
| archived | false |
| disabled | false |
| homepage | https://github.com/jedisherpa/grok-build-tauri-control-panel |
| requested_ref | not separately supplied |
| access_method | GitHub connector metadata plus an already-present local git checkout at `/workspace` |
| result | repository object returned; commit `baa890860d7f6b703757e62f9b58b33a7fe82648` returned by the public commits API |
| html_commit | https://github.com/jedisherpa/grok-build-tauri-control-panel/commit/baa890860d7f6b703757e62f9b58b33a7fe82648 |
| commit_date_utc | 2026-10-07T14:36:36Z |
| commit_subject | Teach See Cubed to queue a numbered build and hang its sheets from the lattice. |
| retrieval | 2026-12-10, this run |

Normalizer on `jedisherpa/grok-build-tauri-control-panel` exited 0 and returned kind `github`. It does not prove access. Access is the connector result above, not the normalizer flag (`access_verified` false, `ref_verified` false).

A 404 was not returned for this target. The skill repository `jedisherpa/renaissance-skills` is a different repository; anonymous clone of that skill repo returned 404, while the connector read of commit `a95caa25570067ee5220822680ec3cabfb48aade` succeeded. That 404 was not used to substitute a different skill source.

## Open pull-request heads sampled

`gh` listed open pull requests. `git merge-base --is-ancestor` compared each head to local `HEAD`. This is connector plus local git evidence, not a file in the product tree.

Ancestor of HEAD (already contained): 16 `42a2bd5868dc8d40d12113090f3acfa160d5c931`, 15 `b6f10b0922f75c88be11c80220be9c786adabce9`, 12 `c4750af791e7f17c7ded3daeda77e1f43ee0d0f1`, 11 `ea95a94f90c2672696d584d2c626ee43ff32a165`, 10 `ac3eb21c35278b17b8f7bed5fe0379e17aad4492`, 9 `0242be3f5d8bc2c6535a08d2f0031638c6ed8d76`, 8 `d8a89ca89d84280a32f113a11729369499cdf467`, 7 `08afe7f8c6e7388b3469a96bee7b25d3b64e4e70`.

Not an ancestor of HEAD: 24, 23, 22, 21, 20, 18, 14, 13, 6, 5, 2. Several of those titles resemble commit subjects that do appear in `git log` of HEAD, under different SHAs. Diffs of those pull requests were not read. Do not treat the open list as either unfinished work or already-landed work without that comparison.

## Checks

| Check | Status | Note |
| --- | --- | --- |
| exact target read | PASS | connector repository object |
| no substitute repo | PASS | this repository only |
| credentials omitted | PASS | no remote credential URL and no secret body stored |
