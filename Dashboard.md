# Dashboard

## Needs Michael's attention

Attention queue checked: **November 17, 2026, 17:31 UTC**.

| Status | Item | Your action | Blocking? |
| --- | --- | --- | --- |
| 🟡 Approval requested | [PR #957: corrected Result output composition](https://github.com/milyin/prebindgen/pull/957#issuecomment-6955778182) | Review and explicitly approve head `5d169b15425af98d724784a8befe8eec3429e4e3`. All six current-head CI checks pass and Astra reports no findings. Earlier approval covered a different head. | Blocks merge; no auto-merge enabled. |
| 🟡 Assigned to you | [Issue #1: verify on deduplication](https://github.com/milyin/prebindgen/issues/1) | Review your existing assignment: conflicting captured definitions should fail rather than silently replace each other. Current-`develop` reproduction is still needed. | Open P1 issue; not a new approval request. |
| 🟡 Decision requested | [Verification-evidence reuse](Discussions#reusing-verification-evidence) | Agree on which revision/environment changes require tests and benchmarks to be repeated. | Nonblocking process discussion. |
| 🟡 Decision requested | [Worktree/artifact retention](Discussions#worktree-and-build-artifact-retention) | Agree on retention and evidence requirements before cleanup. | Nonblocking process discussion. |
| 🟡 Decision requested | [Cheaper administrative models](Discussions#cheaper-models-for-bounded-administrative-work) | Discuss which bounded tasks may use a simpler model and what quality checks they need. | Nonblocking process discussion. |

**PRs ready for your approval: #957 only.** Its material correction is published and verified on the exact head above; the earlier approval is not carried forward. No PR has been merged.

Release: **0.6.0**, from `develop`; compatibility/performance comparison: **0.5.1** on `main`.

Last observed: **November 17, 2026, 17:34 UTC**. This is a periodically refreshed snapshot, not a live stream.

🟢 Healthy / verified · 🔵 In progress · 🟡 Pending / warning · 🔴 Blocked · ⚪ Not started / idle

## Development

| Priority | Work | Current state | Assigned agent | Evidence / remaining work |
| --- | --- | --- | --- | --- |
| P0 | Result output composition | 🟢 Correction, CI and Astra review verified; 🟡 renewed approval pending | `codex/gpt-6.1-sol`; review `codex/gpt-6-astra` | [PR #957 current-head review/gates](https://github.com/milyin/prebindgen/pull/957#issuecomment-6955778182), head `5d169b15425af98d724784a8befe8eec3429e4e3`. Both reference-error mapper forms were reproduced and corrected. Stable/MSRV tests and Clippy, real C/Kotlin/JNI/Java boundaries, generated artifacts and docs checks passed locally; all six fresh CI checks pass. Astra reports no findings. Local leak detection and two read-only review reruns remain explicitly unclaimed. |
| P0 | End-to-end 0.5.1 replacement and performance baseline | ⚪ Not started | Unassigned | Inventory consumer migration work and establish comparable downstream build/test/benchmark evidence. |
| P0 | Adapter-author API gap audit | 🟢 Source audit and seven focused tests complete; 🟡 public-example/docs acceptance open | `codex/gpt-6.1-sol` | [Issue #959 execution evidence](https://github.com/milyin/prebindgen/issues/959#issuecomment-6955849661), `develop` `4fbb86a112634a3e418b473b0c86a2ed66c712d2`. Seven selected tests passed, including three generated Rust programs compiled and run; four tests check rejection, directional metadata and callback resolution. These are private fixtures, not an external public adapter tutorial. The public example, obsolete guide/README instructions, occurrence diagnostics and corrected-#957 migration acceptance remain open. No redesign or generator-code changes were made. |
| P1 candidate | Restore examples and verify real consumers | ⚪ Backlog; release scope not yet decided | Unassigned | [Issue #955](https://github.com/milyin/prebindgen/issues/955). |
| P1 candidate | Source API docs and callback argument ownership | ⚪ Backlog; release scope not yet decided | Unassigned | [Issue #953](https://github.com/milyin/prebindgen/issues/953). |
| P1 candidate | JNI lookup caching | ⚪ Backlog; release scope not yet decided | Unassigned | [Issue #958](https://github.com/milyin/prebindgen/issues/958). |

## Release readiness

| Gate | Status | Evidence |
| --- | --- | --- |
| Zenoh pipeline replacement | 🟡 Not yet verified | No completed release-baseline downstream verification recorded. |
| No performance degradation | 🟡 Not yet verified | Comparable end-to-end benchmark evidence still required. |
| Usable adapter-author API and documentation | 🟡 Partially verified; concrete gaps remain | #959 source audit and seven selected tests are complete, including three executed generated-Rust fixtures. A copyable public example, guide corrections and occurrence diagnostics remain open. Private fixture execution does not establish external author usability. |
| PR #957 CI | 🟢 All six current-head checks pass | Verified at `5d169b15425af98d724784a8befe8eec3429e4e3`; the old head's passing checks are not reused. |
| PR #957 review and approval | 🟢 Astra review complete; 🟡 Michael approval pending | Independent `gpt-6-astra` review reports no findings at the exact corrected head. Renewed human review/approval requested; no merge or auto-merge. |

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
| Implementation worker | ⚪ Idle after handoff | `sol-pr957-fix`, `gpt-6.1-sol` with `xhigh` reasoning; tested patch published without extra implementation changes. |
| Adapter API investigator | ⚪ Idle after bounded execution | `sol-audit959`, `gpt-6.1-sol` with `xhigh` reasoning; report/addendum and seven retained passing test receipts verified. No implementation PR opened. |
| Independent reviewer | ⚪ Idle after completed review | `astra-pr957`, `gpt-6-astra` with `xhigh` reasoning; no findings at corrected head, 43 focused tests passed, two additional runtime reruns blocked by read-only temporary-directory creation and covered only by inspected implementation logs. |
| Half-hour monitoring | 🟢 Enabled and scheduled | Native job active with its next run scheduled; gateway active and user-service linger enabled. Old timer tab remains retired. |
| Herdr recovery | 🟢 Verified for server/workspace startup | Earlier isolated start → reuse → stop → restart test passed. Current workers/session references remain live and recorded; production was not stopped. Interrupted worker/build continuation is not certified. |

## Recent completed work

- Published initial release coordination pages and verified wiki writes.
- Created the dedicated Discord project channel.
- Converted the historical codec proposal into investigation issue #959 and closed #902 without merging.
- Obtained Astra review of #957, reproduced its finding and published the tested correction; all six new-head CI checks pass and fresh Astra review has no findings. Renewed human approval is requested; no merge.
- Replaced the timer tab with native half-hour cron and tested isolated headless Herdr recovery.
- Completed #959's source audit and seven selected execution tests; three compile and run generated Rust. No public-example implementation, complete richer-contract verification or generator redesign is claimed.

[Documentation](Documentation) · [Release criteria](Release-0.6.0) · [Discussion proposals](Discussions)

hermes/gpt-6.1-sol-900k
