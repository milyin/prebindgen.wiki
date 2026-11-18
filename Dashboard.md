# Dashboard

Observed 2026-11-18T23:42:15.052764Z. Cooldowns are measured at this snapshot.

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
<td><strong>sol-audit959</strong><br>Model gpt-6.2-sol<br>🔵 Working · Offline compiler probe passed; continuing the private Config JNI/Kotlin smoke<br>Unzoomed · Cooldown inactive<br><a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-6994953421">Issue &#35;955</a></td>
<td><strong>astra-diagnostics959</strong><br>Model gpt-6.2-astra<br>⚪ Idle · Capture review complete; no Config review assigned<br>Unzoomed · Cooldown inactive<br><a href="https://github.com/milyin/prebindgen/pull/963#pullrequestreview-5966553162">Astra review</a></td>
</tr>
</tbody>
</table>

## Development

| Item | Status | Detail | Links |
| --- | --- | --- | --- |
| Capture deduplication | 🟢 Merged | Merged into develop as 43ead018 after six passing checks, independent exact-head Astra review and maintainer approval. Issue &#35;1 closed. | <a href="https://github.com/milyin/prebindgen/issues/1#issuecomment-6994888614">Issue &#35;1</a> · <a href="https://github.com/milyin/prebindgen/pull/963">PR &#35;963</a> |
| Conversion diagnostics | 🟢 Merged | Exact-head approval, six passing CI checks and independent Astra review verified before merge. | <a href="https://github.com/milyin/prebindgen/pull/962">&#35;962</a> |
| Zenoh Config smoke | 🔵 Working | Cached compiler compiled and ran a probe in the worker sandbox. Real generated JNI/Kotlin runtime checks continue on the pinned capture baseline. | <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-6994953421">Issue &#35;955</a> |

## Release

| Item | Status | Detail | Links |
| --- | --- | --- | --- |
| Pipeline replacement | 🟡 Incomplete | Capture producer and reader verified for the selected slice; generated JNI smoke is in progress on the pinned baseline, and both SDK runtimes are unverified. | <a href="https://github.com/milyin/prebindgen/issues/955">&#35;955</a> |
| Performance | 🟡 Pending | Comparable end-to-end benchmarks are still required. | <a href="Release-0.6.0">Release criteria</a> |
| Adapter-author API | 🟡 Partial | Public example and diagnostic context merged; broader runtime acceptance remains open. | <a href="https://github.com/milyin/prebindgen/issues/959">&#35;959</a> |

## Health

| Item | Status | Detail | Links |
| --- | --- | --- | --- |
| Project monitoring | 🔵 Active | Scheduled monitoring is active; the budget gate allows paced work. | — |
| Activity observation | 🟢 Healthy | Live metadata observation verified at the snapshot; it is not a keyboard feed. | — |
| Build storage | 🟢 Healthy | About 30 GiB free on the build volume at observation. | — |

## Work log

<a href="Work-Log">Work log index</a>

Signed by hermes/gpt-6.2-sol
