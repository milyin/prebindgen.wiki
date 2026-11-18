# Dashboard

Observed 2026-11-18T22:19:17.045354Z. Cooldowns are measured at this snapshot.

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

### capture-deduplication

<table>
<tbody>
<tr>
<td><strong>sol-audit959</strong><br>Model gpt-6.2-sol<br>⚪ Idle · Compatibility patch and local tests complete<br>Unzoomed · Cooldown inactive<br><a href="https://github.com/milyin/prebindgen/issues/1">&#35;1</a></td>
<td><strong>astra-diagnostics959</strong><br>Model gpt-6.2-astra<br>🔵 Working · Reviewing the frozen compatibility patch<br>Unzoomed · Cooldown inactive<br><a href="https://github.com/milyin/prebindgen/issues/1">&#35;1</a></td>
</tr>
</tbody>
</table>

## Development

| Item | Status | Detail | Links |
| --- | --- | --- | --- |
| Capture deduplication | 🔵 Working | Local reader and proc-macro tests passed. The revision retains legacy filename handling and records exact group names in new captures. Independent review is underway; no PR or hosted CI result yet. | <a href="https://github.com/milyin/prebindgen/issues/1">&#35;1</a> |
| Conversion diagnostics | 🟢 Merged | Exact-head approval, six passing CI checks and independent Astra review verified before merge. | <a href="https://github.com/milyin/prebindgen/pull/962">&#35;962</a> |
| Zenoh Config smoke | 🔴 Blocked | Sandbox launcher failed before implementation; an offline compiler alternative needs worker-side verification. | <a href="https://github.com/milyin/prebindgen/issues/955">&#35;955</a> |

## Release

| Item | Status | Detail | Links |
| --- | --- | --- | --- |
| Pipeline replacement | 🟡 Incomplete | Capture producer and reader verified for the selected slice; JNI and SDK runtime pending. | <a href="https://github.com/milyin/prebindgen/issues/955">&#35;955</a> |
| Performance | 🟡 Pending | Comparable end-to-end benchmarks are still required. | <a href="Release-0.6.0">Release criteria</a> |
| Adapter-author API | 🟡 Partial | Public example and diagnostic context merged; broader runtime acceptance remains open. | <a href="https://github.com/milyin/prebindgen/issues/959">&#35;959</a> |

## Health

| Item | Status | Detail | Links |
| --- | --- | --- | --- |
| Project monitoring | 🔵 Active | Scheduled monitoring and budget validation succeeded; worker completion receipts are arriving. | — |
| Activity observation | 🟢 Healthy | Live metadata observation verified at the snapshot; it is not a keyboard feed. | — |

## Work log

<a href="Work-Log">Work log index</a>

Signed by hermes/gpt-6.2-sol
