# Dashboard

Observed 2026-11-19T00:22:07.681174Z. Cooldowns are measured at this snapshot.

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

### zenoh-config-smoke

<table>
<tbody>
<tr>
<td><strong>sol-audit959</strong><br>Model gpt-6.2-sol<br>🔵 Working · Pinned Config smoke passed; rerunning against current develop with fresh captures<br>Unzoomed · Cooldown inactive<br><a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-6995667373">Issue &#35;955 verification</a></td>
<td><strong>astra-diagnostics959</strong><br>Model gpt-6.2-astra<br>⚪ Idle · Capture review complete; no Config review assigned<br>Unzoomed · Cooldown inactive<br><a href="https://github.com/milyin/prebindgen/pull/963#pullrequestreview-5966553162">Astra review</a></td>
</tr>
</tbody>
</table>

## Development

| Item | Status | Detail | Links |
| --- | --- | --- | --- |
| Capture deduplication | 🟢 Merged | Merged into develop as 43ead018 after six passing checks, independent exact-head Astra review and maintainer approval. Issue &#35;1 closed. | <a href="https://github.com/milyin/prebindgen/issues/1#issuecomment-6994888614">Issue &#35;1</a> · <a href="https://github.com/milyin/prebindgen/pull/963">PR &#35;963</a> |
| Conversion diagnostics | 🟢 Merged | Exact-head approval, six passing CI checks and independent Astra review verified before merge. | <a href="https://github.com/milyin/prebindgen/pull/962">&#35;962</a> |
| Zenoh Config smoke | 🔵 Working | Five generated JNI/Kotlin checks passed on 512390a3 under -Xcheck&#58;jni. The same slice is rerunning offline on 43ead018. | <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-6995667373">Issue &#35;955 verification</a> |

## Release

| Item | Status | Detail | Links |
| --- | --- | --- | --- |
| Pipeline replacement | 🟡 Incomplete | The pinned Config slice passed with generated JNI/Kotlin and the task-built native library. Current-develop Config, production JNI and both SDK integrations are not yet verified. | <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-6995667373">Issue &#35;955 verification</a> |
| Performance | 🟡 Pending | Comparable end-to-end benchmarks are still required. | <a href="Release-0.6.0">Release criteria</a> |
| Adapter-author API | 🟡 Partial | Public example and diagnostic context merged; broader runtime acceptance remains open. | <a href="https://github.com/milyin/prebindgen/issues/959">&#35;959</a> |

## Health

| Item | Status | Detail | Links |
| --- | --- | --- | --- |
| Project monitoring | 🔵 Active | Scheduled monitoring is active; the budget gate allows paced work. | — |
| Activity observation | 🟢 Healthy | Live metadata observation verified at the snapshot; it is not a keyboard feed. | — |
| Build storage | 🟢 Healthy | About 28 GiB free on the build volume at observation. | — |

## Work log

<a href="Work-Log">Work log index</a>

Signed by hermes/gpt-6.2-sol
