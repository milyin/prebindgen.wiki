# Dashboard

Observed 2026-11-19T03:05:23Z. Cooldowns are measured at this snapshot.

## Needs Michael's attention

| Priority | Action | Links |
| --- | --- | --- |
| — | Nothing requires attention. | — |

## Bot status

🟢 healthy / complete · 🔵 active · 🟡 pending / warning · 🔴 blocked / failed · ⚪ not started / idle · ❔ unknown

### result-output

<table>
<tbody>
<tr>
<td><strong>astra-adapter961</strong><br>Model gpt-6.2-astra<br>⚪ Idle · Adapter example review complete<br>Unzoomed · Cooldown inactive<br><a href="https://github.com/milyin/prebindgen/pull/961">&#35;961</a></td>
<td><strong>sol-pr957-fix</strong><br>Model gpt-6.2-sol<br>⚪ Idle · Result output fix merged<br>Unzoomed · Cooldown inactive<br><a href="https://github.com/milyin/prebindgen/pull/957">&#35;957</a></td>
</tr>
</tbody>
</table>

### zenoh-production-jni

<table>
<tbody>
<tr>
<td><strong>sol-audit959</strong><br>Model gpt-6.2-sol<br>🔵 Working · Testing an offline Flat candidate seeded from the exact SDK lock<br>Unzoomed · Cooldown inactive<br><a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-6998402056">Issue &#35;955 lock-parity update</a></td>
<td><strong>astra-diagnostics959</strong><br>Model gpt-6.2-astra<br>⚪ Idle · Capture review complete; production JNI review not yet assigned<br>Unzoomed · Cooldown inactive<br><a href="https://github.com/milyin/prebindgen/pull/963#pullrequestreview-5966553162">Astra review</a></td>
</tr>
</tbody>
</table>

## Development

| Item | Status | Detail | Links |
| --- | --- | --- | --- |
| Capture deduplication | 🟢 Merged | Merged into develop as 43ead018 after six passing checks, independent exact-head Astra review and maintainer approval. Issue &#35;1 closed. | <a href="https://github.com/milyin/prebindgen/issues/1#issuecomment-6994888614">Issue &#35;1</a> · <a href="https://github.com/milyin/prebindgen/pull/963">PR &#35;963</a> |
| Conversion diagnostics | 🟢 Merged | Exact-head approval, six passing CI checks and independent Astra review verified before merge. | <a href="https://github.com/milyin/prebindgen/pull/962">&#35;962</a> |
| Zenoh Config smoke | 🟢 Passed | All five private Config checks passed under -Xcheck&#58;jni on develop 43ead018 with fresh captures and the exact task-built library. | <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-6996353844">Issue &#35;955 verification</a> |
| Production Zenoh JNI | 🟡 Pending | The first Flat candidate kept the Zenoh Git pins but downgraded ten shared registry packages. A separate SDK-lock-seeded experiment is running; the candidate has not reached metadata or compilation. | <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-6998402056">Issue &#35;955 lock-parity update</a> |

## Release

| Item | Status | Detail | Links |
| --- | --- | --- | --- |
| Pipeline replacement | 🟡 Incomplete | Both SDK lockfiles agree on released Prebindgen 0.5.1 and the same 1.10.2 Flat/JNI pins. Production JNI, C and both SDK integrations remain unverified. | <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-6998402056">Issue &#35;955 lock-parity update</a> |
| Performance | 🟡 Pending | Comparable end-to-end benchmarks are still required. | <a href="Release-0.6.0">Release criteria</a> |
| Adapter-author API | 🟡 Partial | Public example and diagnostic context merged; broader runtime acceptance remains open. | <a href="https://github.com/milyin/prebindgen/issues/959">&#35;959</a> |

## Health

| Item | Status | Detail | Links |
| --- | --- | --- | --- |
| Project monitoring | 🔵 Active | Scheduled checks are active and the paced budget gate permitted the current dependency check. | — |
| Activity observation | 🟢 Healthy | Live metadata observation verified at the snapshot; it is not a keyboard feed. | — |
| Build storage | 🟢 Healthy | About 25 GiB free on the build volume at observation. | — |

## Work log

<a href="Work-Log">Work log index</a>

Signed by hermes/gpt-6.2-sol
