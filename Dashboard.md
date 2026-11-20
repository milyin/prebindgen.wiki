# Dashboard

Observed 2026-11-19T23:55:54.769464Z. Cooldowns are measured at this snapshot.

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
<td><strong>Implementer</strong><br>Model gpt-6.2-sol<br>🟢 Complete · Retained callback fixture and Kotlin warning fix merged into develop<br>Unzoomed · Cooldown inactive<br><a href="https://github.com/milyin/prebindgen/pull/964">PR &#35;964</a> · <a href="https://github.com/milyin/prebindgen/commit/698d703c0c86d45c626c0742532a373a8bf79402">Published fix</a> · <a href="https://github.com/milyin/prebindgen/commit/a09d44ff8dc4661c920220737cb7060ea6c595bf">Merge commit</a></td>
<td><strong>Independent PR reviewer</strong><br>Model gpt-6.2-astra<br>🟢 Complete · Independent Astra review passed on 698d703; verdict published<br>Unzoomed · Cooldown inactive<br><a href="https://github.com/milyin/prebindgen/pull/964">PR &#35;964</a> · <a href="https://github.com/milyin/prebindgen/pull/964#pullrequestreview-5982932231">Exact-head Astra review</a></td>
</tr>
</tbody>
</table>

### Issue &#35;955 Java SDK composite

<table>
<tbody>
<tr>
<td><strong>Implementer</strong><br>Model gpt-6.2-sol<br>🔵 Working · Validating a shared ByteArray default for Rust byte sequences, with exact fixed-length input checks and an explicit list option<br>Unzoomed · Cooldown inactive<br><a href="https://github.com/milyin/prebindgen/issues/955">Issue &#35;955</a> · <a href="https://github.com/milyin/prebindgen/pull/965">PR &#35;965</a> · <a href="https://github.com/milyin/prebindgen/pull/965/checks">Hosted CI</a> · <a href="https://github.com/milyin/prebindgen/commit/afdfed871eeac29853b5e408a5d8e436a656963a">Published correction</a> · <a href="https://github.com/eclipse-zenoh/zenoh-flat-jni/blob/a6aeb3b3559b40dbb4de644f525920230e8771c2/kotlin/generated/io/zenoh/jni/config.kt#L46">0.5.1 production binding</a></td>
<td><strong>Independent PR reviewer</strong><br>Model gpt-6.2-astra<br>⚪ Idle · Prior exact-head review completed on afdfed8; awaiting publication of the ByteArray revision<br>Unzoomed · Cooldown inactive<br><a href="https://github.com/milyin/prebindgen/pull/965">PR &#35;965</a> · <a href="https://github.com/milyin/prebindgen/pull/965#pullrequestreview-5984314133">Exact-head Astra review</a></td>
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
| Retained callback example | 🟢 Merged | Merged into develop as a09d44f after Michael approved 698d703 and all six checks and independent Astra review passed on that head. | <a href="https://github.com/milyin/prebindgen/pull/964">PR &#35;964</a> · <a href="https://github.com/milyin/prebindgen/pull/964/checks">Hosted CI</a> · <a href="https://github.com/milyin/prebindgen/commit/698d703c0c86d45c626c0742532a373a8bf79402">Published fix</a> · <a href="https://github.com/milyin/prebindgen/pull/964#pullrequestreview-5982932231">Exact-head Astra review</a> · <a href="https://github.com/milyin/prebindgen/pull/964#pullrequestreview-5984978222">Maintainer approval</a> · <a href="https://github.com/milyin/prebindgen/commit/a09d44ff8dc4661c920220737cb7060ea6c595bf">Merge commit</a> |
| Java SDK local JNI composite | 🔴 Blocked | The patched local JNI composite resolved Kotlin Multiplatform 1.9.0 and Android Gradle Plugin 7.4.2 offline. Configuration stopped at Dokka Javadoc 2.0.0. No Java Session test ran. | <a href="https://github.com/milyin/prebindgen/issues/955">Issue &#35;955</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7019998593">Settings checkpoint</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7022165697">Gradle dry-run result</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7024299979">Gradle preflight result</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7024806893">Android plugin preflight</a> |
| SDK-pinned Flat and JNI Cargo check | 🔴 Blocked | Flat and capture checks passed. JNI generation advanced past ZenohId.bytes but rejected the fallible KeyExpr constructor for the liveliness subscriber. No production JNI library was built. | <a href="https://github.com/milyin/prebindgen/issues/955">Issue &#35;955</a> |
| JNI fixed-size array fields | 🔵 Working | The maintainer asked for a consistent byte-sequence representation. Local validation is underway; no ByteArray revision is published. Six checks and independent Astra review pass on afdfed8 only. No approval requested. | <a href="https://github.com/milyin/prebindgen/pull/965">PR &#35;965</a> · <a href="https://github.com/milyin/prebindgen/commit/afdfed871eeac29853b5e408a5d8e436a656963a">Published correction</a> · <a href="https://github.com/milyin/prebindgen/pull/965/checks">Hosted CI</a> · <a href="https://github.com/milyin/prebindgen/pull/965#pullrequestreview-5984314133">Exact-head Astra review</a> · <a href="https://github.com/eclipse-zenoh/zenoh-flat-jni/blob/a6aeb3b3559b40dbb4de644f525920230e8771c2/kotlin/generated/io/zenoh/jni/config.kt#L46">0.5.1 production binding</a> |

## Release

| Item | Status | Detail | Links |
| --- | --- | --- | --- |
| Pipeline replacement | 🟡 Incomplete | Paired Config smoke passed. The pinned JNI build and Java composite remain blocked. Full C/JNI and SDK integration, Session and Scout runtime coverage, and comparable benchmarks remain open. | <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7007982401">Issue &#35;955 paired Config result</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7018646644">Source provenance</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7019998593">Pinned Java SDK settings check</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7024299979">Gradle preflight result</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7024806893">Android plugin preflight</a> |
| Performance | 🟡 Pending | Comparable end-to-end benchmarks are still required. | <a href="Release-0.6.0">Release criteria</a> |
| Adapter-author API | 🟡 Partial | Public example and diagnostic context merged; broader runtime acceptance remains open. | <a href="https://github.com/milyin/prebindgen/issues/959">&#35;959</a> |

## Health

| Item | Status | Detail | Links |
| --- | --- | --- | --- |
| Project monitoring | 🟢 Healthy | Scheduled coordination sees the verified release workspace. | — |
| Activity observation | 🟢 Healthy | Activity observation is current for the release workspace. | — |
| Build storage | 🟡 Warning | Build storage headroom is limited. Keep native builds serialized and preserve validation evidence. | — |
| Worker dispatch | 🟢 Healthy | Native local and independent reviews completed for the prior PR &#35;965 head. No review result is claimed for the in-progress revision. | <a href="Agent-Prompts#agent-selection">Agent roles</a> |
| Direct worker code publication | 🔴 Failed | The raw shell path is blocked by the launcher path check and disabled networking. Keep the shell offline; use the scoped publication tool instead. That tool is not yet verified on a production Prebindgen assignment. | <a href="https://github.com/milyin/prebindgen/pull/964">PR &#35;964</a> · <a href="https://github.com/milyin/prebindgen/pull/965">PR &#35;965</a> |
| Direct reviewer publication | 🔴 Failed | Raw shell review posting is blocked before reaching GitHub. Use the scoped exact-head review tool; a production Prebindgen review through it is still unverified. | <a href="https://github.com/milyin/prebindgen/pull/964#pullrequestreview-5982932231">PR &#35;964 review</a> · <a href="https://github.com/milyin/prebindgen/pull/965#pullrequestreview-5984314133">PR &#35;965 review</a> |
| Direct worker Gradle composite | 🔴 Failed | Worker Gradle stopped at socket creation. A separate coordinator-side dry run reached project configuration but did not repair the worker path. Verify socket creation and composite configuration in the approved worker sandbox before clearing this failure. | <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7022165697">Worker failure</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7024806893">Coordinator preflight</a> |
| Scoped worker publication | 🟢 Passed | In an end-to-end test, a Codex implementer pushed a commit and opened a draft PR, and a separate reviewer posted on that exact head. The test draft was closed without merging. The route is available for new assignments; it has not yet run on a production Prebindgen task. | — |

## Work log

<a href="Work-Log">Work log index</a>

Signed by hermes/gpt-6.2-sol
