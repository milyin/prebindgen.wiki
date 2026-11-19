# Dashboard

Observed 2026-11-19T19:51:05.342990Z. Cooldowns are measured at this snapshot.

## Needs Michael's attention

| Priority | Action | Links |
| --- | --- | --- |
| — | Nothing requires attention. | — |

## Bot status

🟢 healthy / complete · 🔵 active · 🟡 pending / warning · 🔴 blocked / failed · ⚪ not started / idle · ❔ unknown

### PR &#35;964 Kotlin warning

<table>
<tbody>
<tr>
<td><strong>Implementer</strong><br>Model gpt-6.2-sol<br>🔵 Working · Address the Kotlin warnings-as-errors regression and obtain local review<br>Unzoomed · Cooldown inactive<br><a href="https://github.com/milyin/prebindgen/pull/964">PR &#35;964</a> · <a href="https://github.com/milyin/prebindgen/pull/964#issuecomment-7010718745">Requested fix</a></td>
<td><strong>Independent PR reviewer</strong><br>Model gpt-6.2-astra<br>⚪ Idle · Awaiting publication of the corrected head<br>Unzoomed · Cooldown inactive<br><a href="https://github.com/milyin/prebindgen/pull/964">PR &#35;964</a></td>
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
| Retained callback example | 🔵 Working | All six hosted checks pass at cc01205. A fresh implementer is working from the retained Kotlin warning correction. It has not been published; the corrected head still needs passing CI and independent Astra review. | <a href="https://github.com/milyin/prebindgen/pull/964">PR &#35;964</a> · <a href="https://github.com/milyin/prebindgen/pull/964/checks">Hosted CI</a> · <a href="https://github.com/milyin/prebindgen/pull/964#issuecomment-7010718745">Requested fix</a> |

## Release

| Item | Status | Detail | Links |
| --- | --- | --- | --- |
| Pipeline replacement | 🟡 Incomplete | The pinned Java SDK settings applied Foojay and selected the local JNI composite offline. The paired Config smoke passed. Full C/JNI and SDK integration, Session/Scout runtime coverage, and comparable benchmarks remain open. | <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7007982401">Issue &#35;955 paired Config result</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7018646644">Source provenance</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7019998593">Pinned Java SDK settings check</a> |
| Performance | 🟡 Pending | Comparable end-to-end benchmarks are still required. | <a href="Release-0.6.0">Release criteria</a> |
| Adapter-author API | 🟡 Partial | Public example and diagnostic context merged; broader runtime acceptance remains open. | <a href="https://github.com/milyin/prebindgen/issues/959">&#35;959</a> |

## Health

| Item | Status | Detail | Links |
| --- | --- | --- | --- |
| Project monitoring | 🟢 Healthy | Scheduled coordination sees the verified release workspace. | — |
| Activity observation | 🟢 Healthy | Activity observation is current for the release workspace. | — |
| Build storage | 🟢 Healthy | Storage is sufficient. The interrupted native builds competed for memory; run memory-heavy builds one at a time. | — |
| Worker dispatch | 🟢 Healthy | A fresh implementer started with native local review configured. The independent reviewer remains idle until publication. | <a href="Agent-Prompts#agent-selection">Agent roles</a> |

## Work log

<a href="Work-Log">Work log index</a>

Signed by hermes/gpt-6.2-sol
