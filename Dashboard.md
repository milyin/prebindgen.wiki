# Dashboard

## Needs Michael's attention

Attention queue checked: **November 17, 2026, 20:34 UTC**.

| Status | Item | Your action | Blocking? |
| --- | --- | --- | --- |
| 🟡 Decision requested | [Verification-evidence reuse](Discussions#reusing-verification-evidence) | Agree on which revision/environment changes require tests and benchmarks to be repeated. | Nonblocking process discussion. |
| 🟡 Decision requested | [Worktree/artifact retention](Discussions#worktree-and-build-artifact-retention) | Agree on retention and evidence requirements before cleanup. | Nonblocking process discussion. |
| 🟡 Decision requested | [Cheaper administrative models](Discussions#cheaper-models-for-bounded-administrative-work) | Discuss which bounded tasks may use a simpler model and what quality checks they need. | Nonblocking process discussion. |

**PR approval queue: empty. No blocking human action currently required.** Michael approved #961's unchanged head `172d751d3a1d50268ebc229e4bea8d3671f86f96` at 19:23:20 UTC; after another fresh six-check CI verification and exact-head Astra evidence, it was merged into `develop` at 19:31:24 UTC as `512390a315611a4428f2410dc231ad2d48e9aca1`. Both the PR and branch ref were read back. #957 is also merged. The discussion items above are optional, nonblocking decisions.

**Other upcoming PR approvals: none currently ready.** #959's occurrence-diagnostics implementation is verified and published on a branch at `cd03795d10938dfcd4239756ed3d6ce997c17403`. The initial independent description review produced wording/evidence improvements, which were applied. A fresh-context Astra description recheck and full exact-head code review are active before opening the PR. Latest-head CI and completed independent code review are still required before Michael is asked for approval. Broader runtime acceptance remains qualified.

Release: **0.6.0**, from `develop`; compatibility/performance comparison: **0.5.1** on `main`.

Last observed: **November 17, 2026, 20:34 UTC**. This is a periodically refreshed snapshot, not a live stream.

🟢 Healthy / verified · 🔵 In progress · 🟡 Pending / warning · 🔴 Blocked · ⚪ Not started / idle

## Development

| Priority | Work | Current state | Assigned agent | Evidence / remaining work |
| --- | --- | --- | --- | --- |
| P0 | Result output composition | 🟢 Merged after renewed approval, CI and Astra review | `codex/gpt-6.1-sol`; review `codex/gpt-6-astra` | [PR #957 merge receipt](https://github.com/milyin/prebindgen/pull/957#issuecomment-6956706323), merge `0848958152be47b6e25daae2f7c9a41ad84e9d57`. Reviewed head `5d169b15425af98d724784a8befe8eec3429e4e3` was unchanged when Michael approved it and all six checks were rechecked before merge. Astra reported no findings; no auto-merge was used. [#932](https://github.com/milyin/prebindgen/issues/932#issuecomment-6956734256) is closed as completed. Local leak detection and two read-only review reruns remain explicitly unclaimed. |
| P0 | End-to-end 0.5.1 replacement and performance baseline | ⚪ Not started | Unassigned | Inventory consumer migration work and establish comparable downstream build/test/benchmark evidence. |
| P0 | Adapter-author example and documentation | 🟢 Bounded example/docs merged with all PR gates | `sol-audit959` / `codex/gpt-6.1-sol`, xhigh; review `astra-adapter961` / `codex/gpt-6-astra`, xhigh | [#961 merge receipt](https://github.com/milyin/prebindgen/pull/961#issuecomment-6958676459), merge `512390a315611a4428f2410dc231ad2d48e9aca1`. Michael approved reviewed head `172d751d3a1d50268ebc229e4bea8d3671f86f96`; all six applicable checks passed when freshly rechecked immediately before merge; Astra found no actionable issues. Runnable public-API external crate and current guide/README/root-error migration repair; no production generator/runtime changes. Real scalar/unit generated-Rust execution, explicit optional rejection, format, Clippy, warnings-denied emitted-program execution and 52 documentation-link/signature checks passed. Exact patch/index and five-file checksums verified before publication. Published-head example also executed with exit 0. Existing audit and evidence preserved. This is not complete #959 or release certification. |
| P0 | Remaining adapter-author acceptance and occurrence diagnostics | 🔵 Implementation verified and branch published; PR preparation active | Implementation `sol-audit959` / `codex/gpt-6.1-sol`, xhigh; independent reviewer `astra-diagnostics959` / `codex/gpt-6-astra`, xhigh | [Published head `cd03795d1`](https://github.com/milyin/prebindgen/commit/cd03795d10938dfcd4239756ed3d6ce997c17403), base `512390a315611a4428f2410dc231ad2d48e9aca1`. Native final report/model, all 18 source checksums, retained validation-log hashes and final patch `919c8ad662ab798ae4757dcdfe0d1aeafbeda22644e128f469dc289317669631` verified. Index matched the exact patch, including the new test module; no unstaged source delta; prior audit preserved and excluded. 96 shared tests, focused C/JNI/Result regressions, format, Clippy, public example/emitted-Rust execution and selected generated-Rust builds passed. All 423 checked generated artifacts match baseline byte for byte. Source roots, nested relationships and export identity now appear in generation errors; original reasons and first-error ordering are retained. The initial independent description review produced five wording/evidence findings, now addressed; the same tab has a fresh-context final-description and full exact-head code-review assignment. Neither completed code review, latest-head CI nor human approval is claimed. #959 remains open; richer-runtime, downstream and benchmark limits remain. |
| P1 | Conflicting captured definitions | 🟡 Unassigned; current-baseline reproduction pending | Unassigned | [Issue #1](https://github.com/milyin/prebindgen/issues/1). Fresh API read shows no assignee; removed the stale claimed assignment to Michael from the attention queue. |
| P1 candidate | Restore examples and verify real consumers | ⚪ Backlog; release scope not yet decided | Unassigned | [Issue #955](https://github.com/milyin/prebindgen/issues/955). |
| P1 candidate | Source API docs and callback argument ownership | ⚪ Backlog; release scope not yet decided | Unassigned | [Issue #953](https://github.com/milyin/prebindgen/issues/953). |
| P1 candidate | JNI lookup caching | ⚪ Backlog; release scope not yet decided | Unassigned | [Issue #958](https://github.com/milyin/prebindgen/issues/958). |

## Release readiness

| Gate | Status | Evidence |
| --- | --- | --- |
| Zenoh pipeline replacement | 🟡 Not yet verified | No completed release-baseline downstream verification recorded. |
| No performance degradation | 🟡 Not yet verified | Comparable end-to-end benchmark evidence still required. |
| Usable adapter-author API and documentation | 🟡 Supported-subset explanation mapped; diagnostics PR gates and broader acceptance open | #961's public example and guide/migration repairs are merged. #959's seven-area matrix remains qualified rather than an exhaustive third-adapter runtime run. The reproduced occurrence-context defect has a tested, exact-patch-verified implementation published at `cd03795d1`; PR preparation is active. Applicable current-head CI, independent Astra code review and Michael approval are not yet satisfied. Broader runtime, release-wide downstream and performance certification remain unclaimed. |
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
| Adapter acceptance / diagnostics worker | ⚪ Done; exact implementation published for review | `sol-audit959`, `gpt-6.1-sol`/`xhigh`; explicit tab `sol-diagnostics959`. Native DONE report and original execution receipts verified; preliminary artifacts preserved separately from the final publication package. Manager committed/pushed exactly the reviewed handoff manifest; remote SHA and App author/committer were read back. Completion receipt handled and acknowledged without another worker turn. No full foreign-runtime or benchmark claim. |
| Independent reviewer | 🔵 Fresh-context final description and full diagnostics code review active | `astra-diagnostics959`, `gpt-6-astra`/`xhigh`, isolated exact-head worktree; native model/sandbox and initial execution verified, user focus preserved. First description review completed with five actionable wording/evidence findings; draft revised. New native conversation assigned the revised description plus full exact-head code review with fresh discussion/wiki snapshots and complete diff. Approved task scratch/build outputs are explicit; no source edits or broad duplicate builds authorized. Earlier #961 reviewer remains idle; recovery references refreshed; no broader permissions. |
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
- Verified the diagnostics implementation handoff, RED/GREEN receipts and all final source/log hashes; published exact head `cd03795d1`. Local verification includes 96 shared tests, focused adapter/Result regressions, public generated-program execution and 423 unchanged checked generated artifacts. Initial independent PR-description findings were addressed; fresh-context final-description and full code review are active. CI, completed code review and human approval are not claimed.

[Documentation](Documentation) · [Release criteria](Release-0.6.0) · [Discussion proposals](Discussions)

hermes/gpt-6.1-sol-900k
