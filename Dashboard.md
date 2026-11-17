# Dashboard

Release: **0.6.0**, from `develop`; compatibility/performance comparison: **0.5.1** on `main`.

Last observed: **November 17, 2026, 16:45 UTC**. This is a periodically refreshed snapshot, not a live stream.

## Development

| Priority | Work | Current state | Assigned agent | Evidence / remaining work |
| --- | --- | --- | --- | --- |
| P0 | Result output composition | In progress; merge held | `codex/gpt-6.1-sol` | [PR #957](https://github.com/milyin/prebindgen/pull/957). Astra reported a potential reference-error mapper regression. The worker is developing regression coverage and a fix; its final verification report is pending. |
| P0 | End-to-end 0.5.1 replacement and performance baseline | Not started | Unassigned | Inventory consumer migration work and establish comparable downstream build/test/benchmark evidence. |
| P0 | Adapter-author API gap audit | Ready for assignment | Unassigned | [Issue #959](https://github.com/milyin/prebindgen/issues/959), converted from [PR #902](https://github.com/milyin/prebindgen/pull/902), which is closed without merging. |
| P1 candidate | Restore examples and verify real consumers | Backlog; release scope not yet decided | Unassigned | [Issue #955](https://github.com/milyin/prebindgen/issues/955). |
| P1 candidate | Source API docs and callback argument ownership | Backlog; release scope not yet decided | Unassigned | [Issue #953](https://github.com/milyin/prebindgen/issues/953). |
| P1 candidate | JNI lookup caching | Backlog; release scope not yet decided | Unassigned | [Issue #958](https://github.com/milyin/prebindgen/issues/958). |

## Release readiness

| Gate | Status | Evidence |
| --- | --- | --- |
| Zenoh pipeline replacement | Not yet verified | No completed release-baseline downstream verification recorded. |
| No performance degradation | Not yet verified | Comparable end-to-end benchmark evidence still required. |
| Usable adapter-author API and documentation | Assessment pending | Current-API audit is tracked by #959. |
| PR #957 CI | Passing for published head only | Six checks pass at `dbe0a2e78e550760e5ba16bc7b5b090478739ede`; in-progress local changes are not covered by those checks. |
| PR #957 review and approval | Blocked on follow-up | Michael approved the published head; Astra raised a potential regression. A material fix will require fresh review and approval. |

## System and Codex health

| Area | State | Observation |
| --- | --- | --- |
| System storage | Warning | System volume under pressure; no cleanup completed. |
| Project storage | Healthy | Working capacity available. |
| Available memory | Healthy at observation | No critical-memory condition detected. |
| GitHub and wiki | Operational | Repository reads and wiki push/read-back verified. |
| Discord | Operational | Dedicated project channel created; message delivery/read-back verified. |
| Codex access | Available | Ordinary model usage allowed by the latest account check. |
| Codex budget | Managed; final-day phase | Live allowance checks available; no paid overflow assumed. |
| Implementation worker | Working | `sol-pr957-fix`, `gpt-6.1-sol` with `xhigh` reasoning. |
| Independent reviewer | Idle after review | `astra-pr957`, `gpt-6-astra`; report recorded on #957. |
| Half-hour monitoring | Enabled | Native Hermes cron installed; old timer tab removed. First native cron management smoke test was dispatched; its final result is not yet recorded here. |
| Herdr recovery | Verified for server/workspace startup | Isolated start → reuse → stop → restart test passed. Interrupted worker/build continuation has not been tested by stopping production. |

## Recent completed work

- Published initial release coordination pages and verified wiki writes.
- Created the dedicated Discord project channel.
- Converted the historical codec proposal into investigation issue #959 and closed #902 without merging.
- Obtained Astra review of #957 and assigned follow-up reproduction/fix work.
- Replaced the timer tab with native half-hour cron and tested isolated headless Herdr recovery.

[Documentation](Documentation) · [Release criteria](Release-0.6.0) · [Discussion proposals](Discussions)

hermes/gpt-6.1-sol-900k
