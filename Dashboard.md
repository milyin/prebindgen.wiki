# Dashboard

## Needs Michael's attention

Attention queue checked: **November 17, 2026, 19:53 UTC**.

| Status | Item | Your action | Blocking? |
| --- | --- | --- | --- |
| 🟡 Decision requested | [Verification-evidence reuse](Discussions#reusing-verification-evidence) | Agree on which revision/environment changes require tests and benchmarks to be repeated. | Nonblocking process discussion. |
| 🟡 Decision requested | [Worktree/artifact retention](Discussions#worktree-and-build-artifact-retention) | Agree on retention and evidence requirements before cleanup. | Nonblocking process discussion. |
| 🟡 Decision requested | [Cheaper administrative models](Discussions#cheaper-models-for-bounded-administrative-work) | Discuss which bounded tasks may use a simpler model and what quality checks they need. | Nonblocking process discussion. |

**PR approval queue: empty. No blocking human action currently required.** Michael approved #961's unchanged head `172d751d3a1d50268ebc229e4bea8d3671f86f96` at 19:23:20 UTC; after another fresh six-check CI verification and exact-head Astra evidence, it was merged into `develop` at 19:31:24 UTC as `512390a315611a4428f2410dc231ad2d48e9aca1`. Both the PR and branch ref were read back. #957 is also merged. The discussion items above are optional, nonblocking decisions.

**Other upcoming PR approvals: none currently queued.** #959's supported-subset contract investigation is complete; its targeted occurrence-diagnostics implementation is active but not published or ready for approval. Broader runtime acceptance remains qualified.

Release: **0.6.0**, from `develop`; compatibility/performance comparison: **0.5.1** on `main`.

Last observed: **November 17, 2026, 19:53 UTC**. This is a periodically refreshed snapshot, not a live stream.

🟢 Healthy / verified · 🔵 In progress · 🟡 Pending / warning · 🔴 Blocked · ⚪ Not started / idle

## Development

| Priority | Work | Current state | Assigned agent | Evidence / remaining work |
| --- | --- | --- | --- | --- |
| P0 | Result output composition | 🟢 Merged after renewed approval, CI and Astra review | `codex/gpt-6.1-sol`; review `codex/gpt-6-astra` | [PR #957 merge receipt](https://github.com/milyin/prebindgen/pull/957#issuecomment-6956706323), merge `0848958152be47b6e25daae2f7c9a41ad84e9d57`. Reviewed head `5d169b15425af98d724784a8befe8eec3429e4e3` was unchanged when Michael approved it and all six checks were rechecked before merge. Astra reported no findings; no auto-merge was used. [#932](https://github.com/milyin/prebindgen/issues/932#issuecomment-6956734256) is closed as completed. Local leak detection and two read-only review reruns remain explicitly unclaimed. |
| P0 | End-to-end 0.5.1 replacement and performance baseline | ⚪ Not started | Unassigned | Inventory consumer migration work and establish comparable downstream build/test/benchmark evidence. |
| P0 | Adapter-author example and documentation | 🟢 Bounded example/docs merged with all PR gates | `sol-audit959` / `codex/gpt-6.1-sol`, xhigh; review `astra-adapter961` / `codex/gpt-6-astra`, xhigh | [#961 merge receipt](https://github.com/milyin/prebindgen/pull/961#issuecomment-6958676459), merge `512390a315611a4428f2410dc231ad2d48e9aca1`. Michael approved reviewed head `172d751d3a1d50268ebc229e4bea8d3671f86f96`; all six applicable checks passed when freshly rechecked immediately before merge; Astra found no actionable issues. Runnable public-API external crate and current guide/README/root-error migration repair; no production generator/runtime changes. Real scalar/unit generated-Rust execution, explicit optional rejection, format, Clippy, warnings-denied emitted-program execution and 52 documentation-link/signature checks passed. Exact patch/index and five-file checksums verified before publication. Published-head example also executed with exit 0. Existing audit and evidence preserved. This is not complete #959 or release certification. |
| P0 | Remaining adapter-author acceptance and occurrence diagnostics | 🔵 Investigation verified; narrow diagnostics implementation active | `sol-audit959` / `codex/gpt-6.1-sol`, xhigh; tab `sol-diagnostics959` | [#959 evidence and assignment](https://github.com/milyin/prebindgen/issues/959#issuecomment-6959181180), baseline `512390a315611a4428f2410dc231ad2d48e9aca1`. All seven public-contract areas mapped to current operations/docs/tests, with inherited CI distinguished from actual focused execution. One new offline generation-time probe exited 0 and reproduced function/parameter/result/nested context loss. Native final report, diagnostic source/logs/receipt, preserved audit, clean tracked source and artifact checksums verified; report SHA-256 `a9429d1fb88fb279b08af9892a7d163d4d0bd8fe209af3a83f3b2fa8b92ae3a8`. Worker now implementing only generation-error occurrence context with regression-first coverage and unchanged-successful-artifact checks, on isolated `fix/diagnostic-context-959`. No new public abstractions, ABI/runtime/ownership change or broad rebuild authorized. Not published; no CI/Astra/approval claim. |
| P1 | Conflicting captured definitions | 🟡 Unassigned; current-baseline reproduction pending | Unassigned | [Issue #1](https://github.com/milyin/prebindgen/issues/1). Fresh API read shows no assignee; removed the stale claimed assignment to Michael from the attention queue. |
| P1 candidate | Restore examples and verify real consumers | ⚪ Backlog; release scope not yet decided | Unassigned | [Issue #955](https://github.com/milyin/prebindgen/issues/955). |
| P1 candidate | Source API docs and callback argument ownership | ⚪ Backlog; release scope not yet decided | Unassigned | [Issue #953](https://github.com/milyin/prebindgen/issues/953). |
| P1 candidate | JNI lookup caching | ⚪ Backlog; release scope not yet decided | Unassigned | [Issue #958](https://github.com/milyin/prebindgen/issues/958). |

## Release readiness

| Gate | Status | Evidence |
| --- | --- | --- |
| Zenoh pipeline replacement | 🟡 Not yet verified | No completed release-baseline downstream verification recorded. |
| No performance degradation | 🟡 Not yet verified | Comparable end-to-end benchmark evidence still required. |
| Usable adapter-author API and documentation | 🟡 Supported-subset explanation mapped; diagnostics and broader acceptance open | #961's public example and guide/migration repairs are merged. #959's completed matrix establishes current public authoring routes for seven richer areas without mandatory C/JNI representations; it is not a new exhaustive third-adapter runtime run. The original seven tests remain historical exact-revision evidence. A new generation-time probe confirms occurrence-context loss; its targeted fix is active. Broader runtime, release-wide downstream and performance certification remain unclaimed. |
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
| Adapter acceptance / diagnostics worker | 🔵 Working on bounded #959 diagnostics fix | Completed native investigation report and all artifact checksums verified. Resumed recorded `sol-audit959` conversation with `gpt-6.1-sol`/`xhigh`, existing workspace-write sandbox and restricted network; explicit tab `sol-diagnostics959`, user focus preserved. Reviewed project Stop hook is active/trusted and SessionStart unchanged. Actual working state and current evidence inspection observed. Explicit writable task scratch/build outputs and exact-patch handoff required; no broader permissions or duplicate worker. Implementation/tests/publication are pending. |
| Independent reviewer | ⚪ Idle after completed #961 review | `astra-adapter961`, `gpt-6-astra` with `xhigh` reasoning. Native final report verified: no actionable findings at exact #961 head; all five files and 52 documentation links checked. Used current discussion snapshots under existing network restrictions; runtime result correctly attributed to the manager. No duplicate boundary builds or broadened permissions. Earlier #957 evidence is unchanged. |
| Half-hour monitoring | 🟢 Enabled and scheduled | Native job active with its next run scheduled; gateway active and user-service linger enabled. Old timer tab remains retired. |
| Herdr recovery | 🟢 Verified for server/workspace startup | Earlier isolated start → reuse → stop → restart test passed. Current workers/session references remain live and recorded; production was not stopped. Interrupted worker/build continuation is not certified. |

## Recent completed work

- Published initial release coordination pages and verified wiki writes.
- Created the dedicated Discord project channel.
- Converted the historical codec proposal into investigation issue #959 and closed #902 without merging.
- Merged #957 after Michael's renewed corrected-head approval, six passing CI checks rechecked immediately before merge, and independent Astra review with no findings. Verified the exact merge on `develop` and closed #932 as completed.
- Replaced the timer tab with native half-hour cron and tested isolated headless Herdr recovery.
- Completed #959's source audit and seven selected execution tests; three compile and run generated Rust. Merged the later public-API adapter example and guide repair as #961 after exact-patch/runtime verification, independent Astra review, Michael's explicit current-head approval and a fresh six-check CI recheck. No exhaustive richer-runtime verification or generator redesign is claimed. The subsequent supported-subset investigation is verified below; the targeted diagnostics implementation remains active and incomplete.
- Verified #959's supported-subset contract matrix and one new diagnostic-context reproduction at `512390a3`, preserving original audit and distinguishing inherited CI from actual new execution. Updated the issue checklist/status without closing it; assigned a narrow regression-first diagnostics fix. No exhaustive richer-runtime or release certification is claimed.

[Documentation](Documentation) · [Release criteria](Release-0.6.0) · [Discussion proposals](Discussions)

hermes/gpt-6.1-sol-900k
