# Dashboard

Observed 2026-11-20T08:48:18.292763Z. Cooldowns are measured at this snapshot.

## Needs Michael's attention

| Priority | Action | Links |
| --- | --- | --- |
| — | Nothing requires attention. | — |

## Bot status

🟢 healthy / complete · 🔵 active · 🟡 pending / warning · 🔴 blocked / failed · ⚪ not started / idle · ❔ unknown

### Zenoh &#35;955 downstream validation

<table>
<tbody>
<tr>
<td><strong>Shell</strong> · <code>w1:p1</code><br>Model unavailable<br>⚪ Unassigned · No task assigned<br>Unzoomed · Cooldown inactive</td>
<td><strong>Codex</strong> · <code>w1:p2 #955</code><br>Model gpt-6.2-sol<br>🔵 Working · Consolidating the pinned Flat, JNI, Java and Kotlin patches for clean replay and separate local review<br>Unzoomed · Cooldown inactive<br><a href="https://github.com/milyin/prebindgen/issues/955">Issue &#35;955</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7034738769">Issue &#35;955 source audit</a></td>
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
| Java SDK local JNI composite | 🟡 Partial | The worker directly resolved the JVM test classpath and verified the offline Session test task graph against the pinned local JNI composite. Native build and test actions were skipped in the guarded replay. | <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7029933032">Direct worker task-graph verification</a> |
| SDK-pinned Flat and JNI Cargo check | 🟢 Passed | The full locked offline native build passed and retained all 107 call exports. Local Astra review accepted the ownership patch. The Java and Kotlin SDK checkpoints are tracked separately. | <a href="https://github.com/milyin/prebindgen/issues/955">Issue &#35;955</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7030596629">Issue &#35;955 generation checkpoint</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7030921464">Issue &#35;955 generation result</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7031254742">Issue &#35;955 native build result</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7031300976">Issue &#35;955 query payload checkpoint</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7031929414">Issue &#35;955 query ownership result</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7032346907">Issue &#35;955 native build result</a> |
| JNI fixed-size array fields | 🔴 Blocked | All six checks passed and Michael approved a725755. Astra still requires width validation before copying and preservation of borrowed inputs. No merge; fixes need fresh review and approval. | <a href="https://github.com/milyin/prebindgen/pull/965">PR &#35;965</a> · <a href="https://github.com/milyin/prebindgen/commit/a72575569b5c54b7637b0ff6151513e0c86f73c6">Published ByteArray revision</a> · <a href="https://github.com/milyin/prebindgen/pull/965/checks">Hosted CI</a> · <a href="https://github.com/eclipse-zenoh/zenoh-flat-jni/blob/a6aeb3b3559b40dbb4de644f525920230e8771c2/kotlin/generated/io/zenoh/jni/config.kt#L46">0.5.1 production binding</a> · <a href="https://github.com/milyin/prebindgen/pull/965#pullrequestreview-5985903906">Exact-head Astra findings</a> · <a href="https://github.com/milyin/prebindgen/pull/965#pullrequestreview-5986126501">Maintainer approval of a725755</a> |
| Pinned Java SDK integration | 🟢 Passed | The SDK compiled offline; the Session reuse case and 15 encoding, key-expression and query tests passed with JNI checking. The exact loaded native library was verified. Local Astra review found no remaining correctness blockers; patches remain local. | <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7032718927">Issue &#35;955 Java SDK result</a> |
| Pinned Kotlin SDK integration | 🟢 Passed | Offline compilation and 72 focused Linux JVM tests passed with the exact local JNI pair, including Session, Scout and a deferred-query regression. Local Astra review accepted the patch; it remains local and normal Maven builds need the matching JNI artifact. | <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7033110603">Issue &#35;955 Kotlin SDK result</a> |
| Pinned native C consumer | 🟢 Passed | All three C tests passed in default and unstable builds, and all ten examples linked in both. Pub/sub ran without Valgrind. Local Astra review accepted the Flat and C consumer patches; they remain local. | <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7033502344">Issue &#35;955 C consumer result</a> |
| Downstream source provenance | 🟡 Partial | The retained Java benchmark generator matches PR &#35;965 at a725755. Published develop alone cannot reproduce it. The Flat, JNI and SDK patches are still local and need clean replay as one pinned source set. | <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7034738769">Issue &#35;955 source audit</a> · <a href="https://github.com/milyin/prebindgen/pull/965">PR &#35;965</a> |

## Release

| Item | Status | Detail | Links |
| --- | --- | --- | --- |
| Pipeline replacement | 🟡 Incomplete | Focused Java, Kotlin and C tests passed on their recorded inputs. Reproducible downstream patch sets, a matching JNI bundle from the final generator and broader runtime coverage remain open. | <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7007982401">Paired 0.5.1 Config result</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7032718927">Java SDK result</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7033110603">Kotlin SDK result</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7033502344">Issue &#35;955 C consumer result</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7034738769">Issue &#35;955 source audit</a> |
| Performance | 🟡 Partial | Across 36 paired Java loopback trials, median changes versus 0.5.1 were &#43;4.71% at 64 B, −0.84% at 256 B, and &#43;5.78% at 4,096 B. The generator matched PR &#35;965 at a725755, not the final combined tree. Wide variation leaves the no-regression gate open. | <a href="Release-0.6.0">Release criteria</a> · <a href="https://github.com/milyin/prebindgen/issues/955">Issue &#35;955</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7033910928">Issue &#35;955 Java throughput pilot</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7034303805">36-pair Java throughput follow-up</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7034738769">Issue &#35;955 source audit</a> |
| Adapter-author API | 🟡 Partial | Public example and diagnostic context merged; broader runtime acceptance remains open. | <a href="https://github.com/milyin/prebindgen/issues/959">&#35;959</a> |

## Health

| Item | Status | Detail | Links |
| --- | --- | --- | --- |
| Project monitoring | 🟢 Healthy | Scheduled coordination sees the verified release workspace. | — |
| Activity observation | 🟢 Healthy | Activity observation is current for the release workspace. | — |
| Build storage | 🟢 Healthy | The latest guarded sweep removed 19 verified regenerable build directories, reclaiming 10.61 GiB and raising free space from 10.14 to 20.75 GiB. Kept 74 unclassified outputs, 9 with local changes, 5 on protected branches, 5 with evidence or unsafe content, and 4 on unverified branches. No critical pressure remains. | — |
| Worker dispatch | 🔴 Failed | The standalone PR &#35;965 checkout still lacks verified folder trust. Clear only after a fresh commit-capable implementer starts the assigned turn there. The separate linked-worktree Gradle diagnostic did start. | <a href="https://github.com/milyin/prebindgen/wiki/Agent-Prompts/4af68309a5e9b7c8da6bc9d1a24d430b5164918c">Agent-Prompts revision</a> |
| Direct worker code publication | 🔴 Failed | The worker App launcher rejected publication before authentication. Verify a direct authenticated worker push to clear this failure; the coordinator published the accepted tree in the meantime. | <a href="https://github.com/milyin/prebindgen/pull/964">PR &#35;964</a> · <a href="https://github.com/milyin/prebindgen/pull/965">PR &#35;965</a> |
| Direct reviewer publication | 🔴 Failed | Direct publication of the a725755 Astra review failed before authentication. The coordinator relayed the findings; clear only after an authenticated direct reviewer post is verified in the current network-enabled profile. | <a href="https://github.com/milyin/prebindgen/pull/964#pullrequestreview-5982932231">PR &#35;964 review</a> · <a href="https://github.com/milyin/prebindgen/pull/965#pullrequestreview-5984314133">PR &#35;965 review</a> · <a href="https://github.com/milyin/prebindgen/pull/965#pullrequestreview-5985903906">Exact-head Astra findings</a> |
| Direct worker Gradle composite | 🟢 Passed | The approved network-enabled worker sandbox passed Gradle socket startup and offline composite configuration directly. The original worker denial and separate coordinator preflight remain recorded. | <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7022165697">Worker failure</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7024806893">Coordinator preflight</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7029520577">Direct worker verification</a> |
| Native Codex shell networking | 🟢 Passed | Fresh implementer, commit-capable implementer and independent reviewer sessions each reached GitHub over HTTPS directly from the sandboxed shell. Filesystem restrictions remained in place. The custom publication tool was removed. | — |
| Offline Java JVM test classpath | 🟢 Passed | The same worker resolved the missing dependencies in its private cache and verified the offline task graph with the local JNI composite. No Java Session test or successful native build is claimed. | <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7029520577">Direct worker verification</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7029933032">Direct worker task-graph verification</a> |
| Unguarded Gradle composite dry run | 🔴 Failed | The root dry-run flag alone did not prevent Cargo from starting in the included JNI build. The guarded replay disabled actions in both builds. Keep that guard for graph-only checks; the unguarded path is not verified. | <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7029933032">Direct worker task-graph verification</a> |
| Full SDK-pinned JNI native build | 🟢 Passed | The direct worker retry of the full locked offline host build passed after explicit ownership conversion. Both libraries and all 107 call exports were verified. Earlier generation failures are retained; no downstream JVM test was part of this check. | <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7031254742">Issue &#35;955 native build result</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7031300976">Issue &#35;955 query payload checkpoint</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7031929414">Issue &#35;955 query ownership result</a> · <a href="https://github.com/milyin/prebindgen/issues/955#issuecomment-7032346907">Issue &#35;955 native build result</a> |

## Work log

<a href="Work-Log">Work log index</a>

Signed by hermes/gpt-6.2-sol
