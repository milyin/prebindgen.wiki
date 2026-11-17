# Dashboard

## Needs Michael's attention

Attention queue checked: **November 17, 2026, 20:49 UTC**.

| Status | Item | Your action | Blocking? |
| --- | --- | --- | --- |
| 🟡 Review / approval requested | [Diagnostics PR #962](https://github.com/milyin/prebindgen/pull/962) | Review and explicitly approve head `cd03795d10938dfcd4239756ed3d6ce997c17403` if acceptable. All six current-head CI checks passed; independent Astra review found no actionable code issues. | Blocks this PR's merge; no merge or auto-merge without approval. |
| 🟡 Decision requested | [Verification-evidence reuse](Discussions#reusing-verification-evidence) | Agree on which revision/environment changes require tests and benchmarks to be repeated. | Nonblocking process discussion. |
| 🟡 Decision requested | [Worktree/artifact retention](Discussions#worktree-and-build-artifact-retention) | Agree on retention and evidence requirements before cleanup. | Nonblocking process discussion. |
| 🟡 Decision requested | [Cheaper administrative models](Discussions#cheaper-models-for-bounded-administrative-work) | Discuss which bounded tasks may use a simpler model and what quality checks they need. | Nonblocking process discussion. |

**PR approval queue: #962 is ready for Michael's review.** Its exact unchanged head passed all six applicable checks when freshly verified at 20:49 UTC and has a published independent Astra review with no actionable code findings. No approval has been received and no merge is authorized. #961 and #957 are already merged; their approvals are resolved. The discussion items above remain optional, nonblocking decisions.

**Other upcoming PR approvals: none currently ready.** The occurrence-diagnostics work is the ready item above. #959's broader runtime acceptance remains qualified and #955's downstream inventory is source-only.

Release: **0.6.0**, from `develop`; compatibility/performance comparison: **0.5.1** on `main`.

Last observed: **November 17, 2026, 20:49 UTC**. This is a periodically refreshed snapshot, not a live stream.

🟢 Healthy / verified · 🔵 In progress · 🟡 Pending / warning · 🔴 Blocked · ⚪ Not started / idle

## Development

| Priority | Work | Current state | Assigned agent | Evidence / remaining work |
| --- | --- | --- | --- | --- |
| P0 | Result output composition | 🟢 Merged after renewed approval, CI and Astra review | `codex/gpt-6.1-sol`; review `codex/gpt-6-astra` | [PR #957 merge receipt](https://github.com/milyin/prebindgen/pull/957#issuecomment-6956706323), merge `0848958152be47b6e25daae2f7c9a41ad84e9d57`. Reviewed head `5d169b15425af98d724784a8befe8eec3429e4e3` was unchanged when Michael approved it and all six checks were rechecked before merge. Astra reported no findings; no auto-merge was used. [#932](https://github.com/milyin/prebindgen/issues/932#issuecomment-6956734256) is closed as completed. Local leak detection and two read-only review reruns remain explicitly unclaimed. |
| P0 | End-to-end 0.5.1 replacement and performance baseline | 🔵 Source-only inventory active; execution not started | `sol-audit959` / `codex/gpt-6.1-sol`, xhigh; tab `sol-inventory955` | Bounded [#955](https://github.com/milyin/prebindgen/issues/955) assignment: inspect actual local consumer revisions, dependencies, current adapter-API compatibility, callback migration questions, local-JNI selection and acceptance/benchmark drivers. Deliver the smallest concrete isolated migration/build/test handoff. No source edits, builds, tests or benchmarks authorized in this phase; actual end-to-end and performance evidence remains outstanding. |
| P0 | Adapter-author example and documentation | 🟢 Bounded example/docs merged with all PR gates | `sol-audit959` / `codex/gpt-6.1-sol`, xhigh; review `astra-adapter961` / `codex/gpt-6-astra`, xhigh | [#961 merge receipt](https://github.com/milyin/prebindgen/pull/961#issuecomment-6958676459), merge `512390a315611a4428f2410dc231ad2d48e9aca1`. Michael approved reviewed head `172d751d3a1d50268ebc229e4bea8d3671f86f96`; all six applicable checks passed when freshly rechecked immediately before merge; Astra found no actionable issues. Runnable public-API external crate and current guide/README/root-error migration repair; no production generator/runtime changes. Real scalar/unit generated-Rust execution, explicit optional rejection, format, Clippy, warnings-denied emitted-program execution and 52 documentation-link/signature checks passed. Exact patch/index and five-file checksums verified before publication. Published-head example also executed with exit 0. Existing audit and evidence preserved. This is not complete #959 or release certification. |
| P0 | Remaining adapter-author acceptance and occurrence diagnostics | 🟡 PR #962 ready for human review; CI and Astra passed | Implementation `sol-audit959` / `codex/gpt-6.1-sol`, xhigh; review `astra-diagnostics959` / `codex/gpt-6-astra`, xhigh | [PR #962](https://github.com/milyin/prebindgen/pull/962), head `cd03795d10938dfcd4239756ed3d6ce997c17403`, base `512390a315611a4428f2410dc231ad2d48e9aca1`. Exact handoff/index and final patch were verified before publication. 96 shared tests, focused C/JNI/Result regressions, format, Clippy, public example/emitted-Rust execution and selected generated-Rust builds passed; all 423 checked generated artifacts match baseline. [Independent Astra review](https://github.com/milyin/prebindgen/pull/962#pullrequestreview-5946357456) inspected the complete 18-file diff and actual source with no actionable code findings, independently checked the source/log/generated-artifact hashes and clearly attributed prior execution to Sol. The final nonblocking description finding was removed before opening the PR; no code changed. Native model/final report and signed evidence checksum verified, and all 18 source/58 retained log hashes freshly matched. All six latest-head CI checks passed when freshly checked at 20:49 UTC. Human approval and merge remain pending. #959 remains open; richer-runtime, downstream and benchmark limits remain. |
| P1 | Conflicting captured definitions | 🟡 Unassigned; current-baseline reproduction pending | Unassigned | [Issue #1](https://github.com/milyin/prebindgen/issues/1). Fresh API read shows no assignee; removed the stale claimed assignment to Michael from the attention queue. |
| P1 | Restore examples and verify real consumers | 🔵 Bounded source inventory active | `sol-audit959` / `codex/gpt-6.1-sol`, xhigh | [Issue #955](https://github.com/milyin/prebindgen/issues/955). Source-only release-integration inventory described above; actual migrations and execution require a subsequent concrete handoff. |
| P1 candidate | Source API docs and callback argument ownership | ⚪ Backlog; release scope not yet decided | Unassigned | [Issue #953](https://github.com/milyin/prebindgen/issues/953). |
| P1 candidate | JNI lookup caching | ⚪ Backlog; release scope not yet decided | Unassigned | [Issue #958](https://github.com/milyin/prebindgen/issues/958). |

## Release readiness

| Gate | Status | Evidence |
| --- | --- | --- |
| Zenoh pipeline replacement | 🟡 Not yet verified | No completed release-baseline downstream verification recorded. |
| No performance degradation | 🟡 Not yet verified | Comparable end-to-end benchmark evidence still required. |
| Usable adapter-author API and documentation | 🟡 Supported-subset explanation mapped; diagnostics approval and broader acceptance open | #961's public example and guide/migration repairs are merged. #959's seven-area matrix remains qualified rather than an exhaustive third-adapter runtime run. The tested occurrence-context fix is [#962](https://github.com/milyin/prebindgen/pull/962), head `cd03795d1`; independent Astra code review found no actionable issues and all six applicable current-head CI checks passed. Michael's review/explicit approval is now requested. Broader runtime, release-wide downstream and performance certification remain unclaimed. |
| PR #962 CI, review and approval | 🟡 CI/review passed; human approval requested | Exact head `cd03795d10938dfcd4239756ed3d6ce997c17403`. Fresh 20:49 UTC check: Rust stable, Rust 1.85.0, boundaries, generated-boundaries, opaque-layouts and preview all passed. [Signed Astra review](https://github.com/milyin/prebindgen/pull/962#pullrequestreview-5946357456) has no actionable code findings. Ready for Michael's review; no approval, merge or auto-merge. Recheck every applicable check and the reviewed head before merge. |
| PR #961 CI, review and approval | 🟢 Complete and merged | Reviewed head `172d751d3a1d50268ebc229e4bea8d3671f86f96`; six applicable CI checks freshly passed at merge. Independent [`gpt-6-astra`/xhigh review](https://github.com/milyin/prebindgen/pull/961#issuecomment-6957794591) found no actionable issues; Michael explicitly approved that unchanged head. Merge `512390a315611a4428f2410dc231ad2d48e9aca1` verified on both PR and `develop`; no auto-merge. Reviewed-head evidence is not a claim of separate post-merge or downstream verification. |
| PR #957 CI | 🟢 Six reviewed-head checks passed and rechecked at merge | Verified at `5d169b15425af98d724784a8befe8eec3429e4e3`; no older-head result was substituted. This is merge-gate evidence, not release-wide downstream certification. |
| PR #957 review and approval | 🟢 Complete and merged | Independent `gpt-6-astra` review reported no findings at the exact corrected head. Michael renewed approval of that head; merge `0848958152be47b6e25daae2f7c9a41ad84e9d57` was read back from both the PR and `develop`. No auto-merge. |

## System and Codex health

| Area | State | Observation |
| --- | --- | --- |
| System storage | 🟢 Healthy at observation | The earlier capacity warning is no longer present; no manager cleanup was performed in this check. |
| Project storage | 🟢 Healthy | Working capacity available. |
| Available memory | 🟢 Healthy at observation | Focused local builds are serialized; the independent review uses existing artifacts. |
| GitHub and wiki | 🟢 Operational | App-authenticated PR publication and exact pushed SHA read back; wiki writes are verified after push. |
| Shared App authentication | 🟢 Manager and Codex API/Git writes verified | [Worker verification receipt](https://github.com/milyin/prebindgen/issues/960#issuecomment-6957522313) independently read back with exact branch SHA and bot author/committer/actor. Personal login remains separate; mention/webhook handling is not part of this work. |
| Discord | 🟢 Monitor read access verified | Fresh monitor fetched recent project-channel messages; latest human message is unchanged. Its prior request for the wiki link was already answered. Scheduled reports use native delivery. |
| Codex access | 🟢 Available | Live account check permits ordinary model usage. |
| Codex budget | 🔵 Managed; final-day phase | Useful focused work continues within measured allowance; no paid overflow assumed. |
| Result implementation worker | ⚪ Idle after completed merge | `sol-pr957-fix`, `gpt-6.1-sol` with `xhigh` reasoning; tested correction published and merged. |
| Integration-inventory worker | 🔵 Active on source-only #955 handoff | Reused `sol-audit959`, `gpt-6.1-sol`/`xhigh`; explicit tab `sol-inventory955`. Native working state verified; current consumer/discussion/wiki snapshots and exact approved scratch/build-output paths supplied. Diagnostics candidate and prior artifacts remain preserved. No source edits, downloads, builds or benchmarks authorized; recovery references refreshed and user focus preserved. |
| Independent reviewer | ⚪ Done; exact-head diagnostics review published | `astra-diagnostics959`, `gpt-6-astra`/`xhigh`, isolated worktree at `cd03795d1`. Complete code review found no actionable issues; remaining description P3 was removed before publication. Signed evidence and native DONE/model verified; review published at the exact commit and read back. Existing logs/generated artifacts were checked rather than expensive builds repeated. Earlier #961 reviewer remains idle; no broader permissions. |
| Half-hour monitoring | 🟢 Enabled and scheduled | Native job active with its next run scheduled; gateway active and user-service linger enabled. Old timer tab remains retired. |
| Herdr recovery | 🟢 Verified for server/workspace startup | Earlier isolated start → reuse → stop → restart test passed. Current workers/session references remain live and recorded; production was not stopped. Interrupted worker/build continuation is not certified. |

## Recent completed work

- Published initial release coordination pages and verified wiki writes.
- Created the dedicated Discord project channel.
- Converted the historical codec proposal into investigation issue #959 and closed #902 without merging.
- Merged #957 after Michael's renewed corrected-head approval, six passing CI checks rechecked immediately before merge, and independent Astra review with no findings. Verified the exact merge on `develop` and closed #932 as completed.
- Replaced the timer tab with native half-hour cron and tested isolated headless Herdr recovery.
- Completed #959's source audit and seven selected execution tests; three compile and run generated Rust. Merged the later public-API adapter example and guide repair as #961 after exact-patch/runtime verification, independent Astra review, Michael's explicit current-head approval and a fresh six-check CI recheck. No exhaustive richer-runtime verification or generator redesign is claimed. The subsequent supported-subset investigation is verified below; the targeted diagnostics implementation is now published on a branch pending PR/review gates.
- Verified #959's supported-subset contract matrix and one new diagnostic-context reproduction at `512390a3`, preserving original audit and distinguishing inherited CI from actual new execution. Updated the issue checklist/status without closing it; assigned a narrow regression-first diagnostics fix. No exhaustive richer-runtime or release certification is claimed.
- Verified the diagnostics implementation handoff, RED/GREEN receipts and all final source/log hashes; published exact head `cd03795d1` as #962. Local verification includes 96 shared tests, focused adapter/Result regressions, public generated-program execution and 423 unchanged checked generated artifacts. Fresh-context Astra reviewed all 18 files with no actionable code findings; the final description finding was addressed before opening the PR. The signed exact-head review is published and read back, and all six latest-head CI checks freshly passed. Michael's review/approval is requested; no merge or auto-merge.

[Documentation](Documentation) · [Release criteria](Release-0.6.0) · [Discussion proposals](Discussions)

hermes/gpt-6.1-sol-900k
