# Dashboard

Observed 2026-11-19T10:51:01.105856Z. Cooldowns are measured at this snapshot.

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
<td><strong>sol-audit959</strong><br>Model gpt-6.2-sol<br>🔵 Working · Checking the locked 0.5.1 dependency graph using the verified JNI archive<br>Unzoomed · Cooldown inactive<br><a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7006947009">Issue &#35;955 comparator update</a></td>
<td><strong>astra-diagnostics959</strong><br>Model gpt-6.2-astra<br>⚪ Idle · Static review of both exact Config caller patches passed<br>Unzoomed · Cooldown inactive<br><a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7005908023">Issue &#35;955 review and runtime handoff</a></td>
</tr>
</tbody>
</table>

## Development

| Item | Status | Detail | Links |
| --- | --- | --- | --- |
| Capture deduplication | 🟢 Merged | Merged into develop as 43ead018 after six passing checks, independent exact-head Astra review and maintainer approval. Issue &#35;1 closed. | <a href="https://github.com/milyin/prebindgen/issues/1#issuecomment-6994888614">Issue &#35;1</a> · <a href="https://github.com/milyin/prebindgen/pull/963">PR &#35;963</a> |
| Conversion diagnostics | 🟢 Merged | Exact-head approval, six passing CI checks and independent Astra review verified before merge. | <a href="https://github.com/milyin/prebindgen/pull/962">&#35;962</a> |
| Earlier private Config smoke | 🟢 Passed | All five private Config checks passed under -Xcheck&#58;jni on develop 43ead018 with fresh captures and the exact task-built library. | <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-6996353844">Issue &#35;955 verification</a> |
| Zenoh Flat dependencies | 🟢 Passed | Locked offline native-host metadata passed on develop 43ead018 with the SDK pins retained. | <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-6999568757">Issue &#35;955 verification</a> |
| Config JNI candidate | 🟢 Complete | All seven operations emitted from the pinned Flat capture. Generated Rust built into a task-local library, and the generated Kotlin and both SDK Config slices compiled. | <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7006443558">Issue &#35;955 candidate runtime result</a> |
| Production Flat and Config capture | 🟢 Passed | SDK-pinned Flat check, all ten public and raw Config checks, and the matching feature guard passed. Repeat handling and the negative guard case were not exercised. | <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7003012559">Issue &#35;955 verification</a> |
| SDK Config caller migration | 🟡 Partial | Static review and both candidate-only JVM smokes passed. The candidate closed-handle text is confirmed; the baseline runtime and any public impact are not. | <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7006443558">Issue &#35;955 candidate runtime result</a> |
| 0.5.1 Config comparator | 🔵 In progress | First attempt stopped before Cargo metadata. The exact JNI archive is verified and the SDK-locked native-host dependency preflight resumed. No comparator build or JVM run yet. | <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7006947009">Issue &#35;955 comparator update</a> |

## Release

| Item | Status | Detail | Links |
| --- | --- | --- | --- |
| Pipeline replacement | 🟡 Incomplete | Candidate Config smoke passed. The pinned 0.5.1 runtime comparison, full C and JNI builds, and SDK integration remain open. | <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7006947009">Issue &#35;955 comparator update</a> |
| Performance | 🟡 Pending | Comparable end-to-end benchmarks are still required. | <a href="Release-0.6.0">Release criteria</a> |
| Adapter-author API | 🟡 Partial | Public example and diagnostic context merged; broader runtime acceptance remains open. | <a href="https://github.com/milyin/prebindgen/issues/959">&#35;959</a> |

## Health

| Item | Status | Detail | Links |
| --- | --- | --- | --- |
| Project monitoring | 🔵 Active | Scheduled monitoring is active and the current quota gate permits paced work. | — |
| Activity observation | 🟢 Healthy | Live metadata observation verified at the snapshot; it is not a keyboard feed. | — |
| Build storage | 🟢 Healthy | Build space is sufficient for the current slice. Memory-heavy builds run one at a time. | — |

## Work log

<a href="Work-Log">Work log index</a>

Signed by hermes/gpt-6.2-sol
