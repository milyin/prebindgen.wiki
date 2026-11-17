# Dashboard

## Needs Michael's attention

Attention queue checked: **November 17, 2026, 18:11 UTC**.

| Status | Item | Your action | Blocking? |
| --- | --- | --- | --- |
| 🟡 Assigned to you | [Issue #1: verify on deduplication](https://github.com/milyin/prebindgen/issues/1) | Review your existing assignment: conflicting captured definitions should fail rather than silently replace each other. Current-`develop` reproduction is still needed. | Open P1 issue; not a new approval request. |
| 🟡 Decision requested | [Verification-evidence reuse](Discussions#reusing-verification-evidence) | Agree on which revision/environment changes require tests and benchmarks to be repeated. | Nonblocking process discussion. |
| 🟡 Decision requested | [Worktree/artifact retention](Discussions#worktree-and-build-artifact-retention) | Agree on retention and evidence requirements before cleanup. | Nonblocking process discussion. |
| 🟡 Decision requested | [Cheaper administrative models](Discussions#cheaper-models-for-bounded-administrative-work) | Discuss which bounded tasks may use a simpler model and what quality checks they need. | Nonblocking process discussion. |

**PR approval queue: empty.** Michael approved corrected #957 at 17:35:54 UTC; it is now merged into `develop`. No further approval is needed for that head.

**Upcoming, not ready for human approval:** #959's public adapter example and guide repair are in implementation. No PR is open; publication, current-head CI and independent Astra review remain future gates.

Release: **0.6.0**, from `develop`; compatibility/performance comparison: **0.5.1** on `main`.

Last observed: **November 17, 2026, 18:11 UTC**. This is a periodically refreshed snapshot, not a live stream.

🟢 Healthy / verified · 🔵 In progress · 🟡 Pending / warning · 🔴 Blocked · ⚪ Not started / idle

## Development

| Priority | Work | Current state | Assigned agent | Evidence / remaining work |
| --- | --- | --- | --- | --- |
| P0 | Result output composition | 🟢 Merged after renewed approval, CI and Astra review | `codex/gpt-6.1-sol`; review `codex/gpt-6-astra` | [PR #957 merge receipt](https://github.com/milyin/prebindgen/pull/957#issuecomment-6956706323), merge `0848958152be47b6e25daae2f7c9a41ad84e9d57`. Reviewed head `5d169b15425af98d724784a8befe8eec3429e4e3` was unchanged when Michael approved it and all six checks were rechecked before merge. Astra reported no findings; no auto-merge was used. [#932](https://github.com/milyin/prebindgen/issues/932#issuecomment-6956734256) is closed as completed. Local leak detection and two read-only review reruns remain explicitly unclaimed. |
| P0 | End-to-end 0.5.1 replacement and performance baseline | ⚪ Not started | Unassigned | Inventory consumer migration work and establish comparable downstream build/test/benchmark evidence. |
| P0 | Adapter-author API and documentation | 🔵 Public example/guide implementation active; 🟢 earlier bounded audit complete | `sol-audit959` / `codex/gpt-6.1-sol`, xhigh; tab `sol-adapter959` | [#959 implementation assignment](https://github.com/milyin/prebindgen/issues/959#issuecomment-6956706845), based on merged `develop` `0848958152be47b6e25daae2f7c9a41ad84e9d57`. Implement a runnable public-API external-crate adapter and repair stale guide/README/root-error migration instructions, without generator or production-runtime changes. [Earlier seven passing tests](https://github.com/milyin/prebindgen/issues/959#issuecomment-6955849661) remain exact-revision private-fixture evidence, not acceptance of the new example. Occurrence diagnostics and complete richer-contract acceptance stay open. No implementation result or new PR is claimed yet. |
| P1 candidate | Restore examples and verify real consumers | ⚪ Backlog; release scope not yet decided | Unassigned | [Issue #955](https://github.com/milyin/prebindgen/issues/955). |
| P1 candidate | Source API docs and callback argument ownership | ⚪ Backlog; release scope not yet decided | Unassigned | [Issue #953](https://github.com/milyin/prebindgen/issues/953). |
| P1 candidate | JNI lookup caching | ⚪ Backlog; release scope not yet decided | Unassigned | [Issue #958](https://github.com/milyin/prebindgen/issues/958). |

## Release readiness

| Gate | Status | Evidence |
| --- | --- | --- |
| Zenoh pipeline replacement | 🟡 Not yet verified | No completed release-baseline downstream verification recorded. |
| No performance degradation | 🟡 Not yet verified | Comparable end-to-end benchmark evidence still required. |
| Usable adapter-author API and documentation | 🔵 Example/docs work active; 🟡 gate not yet satisfied | #959 source audit and seven selected tests are complete, including three executed generated-Rust fixtures. The public example and guide repair are assigned on the merged contract; implementation/test evidence is pending. Occurrence diagnostics and full richer-contract acceptance remain open. |
| PR #957 CI | 🟢 Six reviewed-head checks passed and rechecked at merge | Verified at `5d169b15425af98d724784a8befe8eec3429e4e3`; no older-head result was substituted. This is merge-gate evidence, not release-wide downstream certification. |
| PR #957 review and approval | 🟢 Complete and merged | Independent `gpt-6-astra` review reported no findings at the exact corrected head. Michael renewed approval of that head; merge `0848958152be47b6e25daae2f7c9a41ad84e9d57` was read back from both the PR and `develop`. No auto-merge. |

## System and Codex health

| Area | State | Observation |
| --- | --- | --- |
| System storage | 🟢 Healthy at observation | The earlier capacity warning is no longer present; no manager cleanup was performed in this check. |
| Project storage | 🟢 Healthy | Working capacity available. |
| Available memory | 🟢 Healthy at observation | Focused local builds are serialized; the independent review uses existing artifacts. |
| GitHub and wiki | 🟢 Operational | Repository publication and comments read back at exact targets; wiki writes are verified after push. |
| Discord | 🟢 Read access verified | Recent human project-channel messages read; scheduled reports use native delivery. |
| Codex access | 🟢 Available | Live account check permits ordinary model usage. |
| Codex budget | 🔵 Managed; final-day phase | Useful focused work continues within measured allowance; no paid overflow assumed. |
| Result implementation worker | ⚪ Idle after completed merge | `sol-pr957-fix`, `gpt-6.1-sol` with `xhigh` reasoning; tested correction published and merged. |
| Adapter example/docs worker | 🔵 Active in existing isolated worktree | `sol-audit959`, `gpt-6.1-sol` with `xhigh` reasoning; tab `sol-adapter959`. The manager advanced its baseline to merged `develop`, preserved the audit, and supplied explicit scratch/build output and a narrow publication-handoff assignment. Live work was observed and its native session recorded; no duplicate worker was spawned. |
| Independent reviewer | ⚪ Idle after completed review | `astra-pr957`, `gpt-6-astra` with `xhigh` reasoning; no findings at corrected head, 43 focused tests passed, two additional runtime reruns blocked by read-only temporary-directory creation and covered only by inspected implementation logs. |
| Half-hour monitoring | 🟢 Enabled and scheduled | Native job active with its next run scheduled; gateway active and user-service linger enabled. Old timer tab remains retired. |
| Herdr recovery | 🟢 Verified for server/workspace startup | Earlier isolated start → reuse → stop → restart test passed. Current workers/session references remain live and recorded; production was not stopped. Interrupted worker/build continuation is not certified. |

## Recent completed work

- Published initial release coordination pages and verified wiki writes.
- Created the dedicated Discord project channel.
- Converted the historical codec proposal into investigation issue #959 and closed #902 without merging.
- Merged #957 after Michael's renewed corrected-head approval, six passing CI checks rechecked immediately before merge, and independent Astra review with no findings. Verified the exact merge on `develop` and closed #932 as completed.
- Replaced the timer tab with native half-hour cron and tested isolated headless Herdr recovery.
- Completed #959's source audit and seven selected execution tests; three compile and run generated Rust. A public example and guide repair are now assigned on the merged contract; their implementation and acceptance remain pending. No complete richer-contract verification or generator redesign is claimed.

[Documentation](Documentation) · [Release criteria](Release-0.6.0) · [Discussion proposals](Discussions)

hermes/gpt-6.1-sol-900k
