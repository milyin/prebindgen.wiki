# Dashboard

Observed 2026-11-19T13:38:37.623792Z. Cooldowns are measured at this snapshot.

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
<td rowspan="2"><strong>sol-audit959</strong><br>Model gpt-6.2-sol<br>🔵 Working · Addressing the Kotlin warnings-as-errors regression<br>Unzoomed · Cooldown inactive<br><a href="https://github.com/milyin/prebindgen/pull/964">PR &#35;964</a> · <a href="https://github.com/milyin/prebindgen/pull/964#issuecomment-7010718745">Requested fix</a></td>
<td><strong>astra-diagnostics959</strong><br>Model gpt-6.2-astra<br>⚪ Idle · Independent exact-head fixture review complete<br>Unzoomed · Cooldown inactive<br><a href="https://github.com/milyin/prebindgen/pull/964">PR &#35;964</a> · <a href="https://github.com/milyin/prebindgen/pull/964#issuecomment-7010718420">Astra review</a></td>
</tr>
<tr>
<td><strong>astra-payload964</strong><br>Model unavailable<br>🔴 Blocked · Startup awaiting folder confirmation; no review assigned<br>Unzoomed · Cooldown inactive</td>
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
| SDK Config caller migration | 🟡 Partial | Astra found no supported route to the injected closed handle in the pinned paths reviewed. Both SDKs clone Config for open and borrow it for scout. This was source review; Session and Scout were not executed. | <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7007982401">Issue &#35;955 paired Config result</a> |
| 0.5.1 Config comparator | 🟢 Passed | Isolated native build and both SDK JVM smoke tests passed. Tested public Config cases matched develop; only the injected internal closed-handle diagnostic differed. | <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7007982401">Issue &#35;955 paired Config result</a> |
| Retained callback example | In work | Six hosted checks passed on cc01205. Independent Astra review confirmed callback behavior but found a new Kotlin warnings-as-errors failure. Returned to the original implementer before maintainer review. | <a href="https://github.com/milyin/prebindgen/pull/964">PR &#35;964</a> · <a href="https://github.com/milyin/prebindgen/pull/964/checks">Hosted CI</a> · <a href="https://github.com/milyin/prebindgen/pull/964#issuecomment-7010718420">Review finding</a> |

## Release

| Item | Status | Detail | Links |
| --- | --- | --- | --- |
| Pipeline replacement | 🟡 Incomplete | Paired Config smoke passed in both SDKs. Public Session and Scout lifecycle, full C and JNI migration, and both SDK integration suites still require execution. | <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7007982401">Issue &#35;955 paired Config result</a> |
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
