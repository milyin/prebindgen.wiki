# Dashboard

## Needs Michael's attention

Attention queue checked: **November 17, 2026, 17:06 UTC**.

| Status | Item | Your action | Blocking? |
| --- | --- | --- | --- |
| 🟡 Assigned to you | [Issue #1: verify on deduplication](https://github.com/milyin/prebindgen/issues/1) | Review your existing assignment: conflicting captured definitions should fail rather than silently replace each other. Current-`develop` reproduction is still needed. | Open P1 issue; not a new approval request. |
| 🟡 Decision requested | [Verification-evidence reuse](Discussions#reusing-verification-evidence) | Agree on which revision/environment changes require tests and benchmarks to be repeated. | Nonblocking process discussion. |
| 🟡 Decision requested | [Worktree/artifact retention](Discussions#worktree-and-build-artifact-retention) | Agree on retention and evidence requirements before cleanup. | Nonblocking process discussion. |
| 🟡 Decision requested | [Cheaper administrative models](Discussions#cheaper-models-for-bounded-administrative-work) | Discuss which bounded tasks may use a simpler model and what quality checks they need. | Nonblocking process discussion. |

**PRs ready for your approval: none at this check.** [PR #957](https://github.com/milyin/prebindgen/pull/957) already has your approval for its published head. The correction must be published, verified in CI and reviewed by Astra before renewed approval is requested; there is no action for you on that follow-up yet.

Release: **0.6.0**, from `develop`; compatibility/performance comparison: **0.5.1** on `main`.

Last observed: **November 17, 2026, 16:49 UTC**. This is a periodically refreshed snapshot, not a live stream.

🟢 Healthy / verified · 🔵 In progress · 🟡 Pending / warning · 🔴 Blocked · ⚪ Not started / idle

## Development

| Priority | Work | Current state | Assigned agent | Evidence / remaining work |
| --- | --- | --- | --- | --- |
| P0 | Result output composition | 🔵 Correction and local verification in progress; 🔴 merge held | `codex/gpt-6.1-sol` | [PR #957](https://github.com/milyin/prebindgen/pull/957). The worker reports reproduced reference-error mapper failures, a focused correction, and passing workspace and real C/Kotlin/JNI boundary checks; its MSRV/final verification and publication handoff remain pending. Local changes are not yet published; a patch is preserved for the publication handoff. |
| P0 | End-to-end 0.5.1 replacement and performance baseline | ⚪ Not started | Unassigned | Inventory consumer migration work and establish comparable downstream build/test/benchmark evidence. |
| P0 | Adapter-author API gap audit | 🔵 In progress: source-only investigation | `codex/gpt-6.1-sol` | [Issue #959](https://github.com/milyin/prebindgen/issues/959). Isolated audit at `develop` revision `4fbb86a112634a3e418b473b0c86a2ed66c712d2`; compare historical #902, merged #903, current contracts and pending #957. Gap matrix and recommendations pending; minimal-adapter execution remains unverified. No redesign or generator-code changes authorized. |
| P1 candidate | Restore examples and verify real consumers | ⚪ Backlog; release scope not yet decided | Unassigned | [Issue #955](https://github.com/milyin/prebindgen/issues/955). |
| P1 candidate | Source API docs and callback argument ownership | ⚪ Backlog; release scope not yet decided | Unassigned | [Issue #953](https://github.com/milyin/prebindgen/issues/953). |
| P1 candidate | JNI lookup caching | ⚪ Backlog; release scope not yet decided | Unassigned | [Issue #958](https://github.com/milyin/prebindgen/issues/958). |

## Release readiness

| Gate | Status | Evidence |
| --- | --- | --- |
| Zenoh pipeline replacement | 🟡 Not yet verified | No completed release-baseline downstream verification recorded. |
| No performance degradation | 🟡 Not yet verified | Comparable end-to-end benchmark evidence still required. |
| Usable adapter-author API and documentation | 🟡 Assessment pending | Current-API audit is tracked by #959. |
| PR #957 CI | 🟡 Passing for published head only | Six checks pass at `dbe0a2e78e550760e5ba16bc7b5b090478739ede`; in-progress local changes are not covered by those checks. |
| PR #957 review and approval | 🔴 Blocked on follow-up | Michael approved the published head; Astra raised a potential regression. A material fix will require fresh review and approval. |

## System and Codex health

| Area | State | Observation |
| --- | --- | --- |
| System storage | 🟡 Warning | System volume under pressure; no cleanup completed. |
| Project storage | 🟢 Healthy | Working capacity available. |
| Available memory | 🟢 Healthy at observation | No critical-memory condition detected. |
| GitHub and wiki | 🟢 Operational | Repository reads and wiki push/read-back verified. |
| Discord | 🟢 Operational | Dedicated project channel created; message delivery/read-back verified. |
| Codex access | 🟢 Available | Ordinary model usage allowed by the latest account check. |
| Codex budget | 🔵 Managed; final-day phase | Live allowance checks available; no paid overflow assumed. |
| Implementation worker | 🔵 Working | `sol-pr957-fix`, `gpt-6.1-sol` with `xhigh` reasoning. |
| Adapter API investigator | 🔵 Working | `sol-audit959`, `gpt-6.1-sol` with `xhigh` reasoning; source-only while native/JVM validation is active. |
| Independent reviewer | ⚪ Idle after review | `astra-pr957`, `gpt-6-astra`; report recorded on #957. |
| Half-hour monitoring | 🟢 Enabled; first native check completed | Native management run completed and Discord delivery was read back. Next check scheduled; gateway active and user-service linger enabled. Old timer tab remains retired. A concurrent wiki-edit warning was investigated; the current page layout is verified. |
| Herdr recovery | 🟢 Verified for server/workspace startup | Isolated start → reuse → stop → restart test passed. Interrupted worker/build continuation has not been tested by stopping production. |

## Recent completed work

- Published initial release coordination pages and verified wiki writes.
- Created the dedicated Discord project channel.
- Converted the historical codec proposal into investigation issue #959 and closed #902 without merging.
- Obtained Astra review of #957 and assigned follow-up reproduction/fix work.
- Replaced the timer tab with native half-hour cron and tested isolated headless Herdr recovery.
- Started the isolated #959 source audit and recorded its scope on the issue; expensive builds remain serialized behind #957 validation.

[Documentation](Documentation) · [Release criteria](Release-0.6.0) · [Discussion proposals](Discussions)

hermes/gpt-6.1-sol-900k
