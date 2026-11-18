# Dashboard

Observed 2026-11-18T09:52:08.557830Z. Cooldowns are measured at this snapshot.

## Needs Michael's attention

| Priority | Action | Links |
| --- | --- | --- |
| Blocking | Choose tooling repair strategy | <a href="Discussions#tooling-deployment-follow-up">Deployment follow-up</a> |

## Bot status

🟢 healthy / complete · 🔵 active · 🟡 pending / warning · 🔴 blocked / failed · ⚪ not started / idle · ❔ unknown

### result-output

<table>
<tbody>
<tr>
<td><strong>astra-adapter961</strong><br>Model GPT-6.2-Astra<br>⚪ Idle · Adapter example review<br>Unzoomed · Cooldown inactive<br><a href="https://github.com/milyin/prebindgen/pull/961">&#35;961</a></td>
<td><strong>sol-pr957-fix</strong><br>Model GPT-6.2-Sol<br>⚪ Idle · Result output fix<br>Unzoomed · Cooldown inactive<br><a href="https://github.com/milyin/prebindgen/pull/957">&#35;957</a></td>
</tr>
</tbody>
</table>

### api-config-audit

<table>
<tbody>
<tr>
<td><strong>sol-audit959</strong><br>Model GPT-6.2-Sol<br>⚪ Idle · Config smoke blocked<br>Unzoomed · Cooldown inactive<br><a href="https://github.com/milyin/prebindgen/issues/955">&#35;955</a></td>
<td><strong>astra-diagnostics959</strong><br>Model GPT-6.2-Astra<br>⚪ Idle · Diagnostics review<br>Unzoomed · Cooldown inactive<br><a href="https://github.com/milyin/prebindgen/pull/962">&#35;962</a></td>
</tr>
</tbody>
</table>

### bot-tooling

<table>
<tbody>
<tr>
<td><strong>sol-bot-tooling</strong><br>Model GPT-6.2-Sol<br>⚪ Idle · Final safety repairs<br>Unzoomed · Cooldown inactive<br><a href="Operations">Operations</a></td>
<td><strong>astra-bot-tooling</strong><br>Model GPT-6.2-Astra<br>⚪ Idle · Deployment review<br>Unzoomed · Cooldown inactive<br><a href="Operations">Operations</a></td>
</tr>
<tr>
<td><strong>sol-app-auth</strong><br>Model GPT-6.2-Sol<br>⚪ Idle · App verification<br>Unzoomed · Cooldown inactive<br><a href="https://github.com/milyin/prebindgen/issues/960">&#35;960</a></td>
<td><strong>sol-bot-security</strong><br>Model GPT-6.2-Sol<br>🔵 Working · Recovery hardening<br>Unzoomed · Cooldown inactive<br><a href="Work-Log">Work log</a></td>
</tr>
</tbody>
</table>

## Development

| Item | Status | Detail | Links |
| --- | --- | --- | --- |
| Result output and adapter example | 🟢 Merged | Reviewed and approved changes published. | <a href="https://github.com/milyin/prebindgen/pull/957">&#35;957</a> · <a href="https://github.com/milyin/prebindgen/pull/961">&#35;961</a> |
| Diagnostics | 🟢 Approved | CI and independent review passed; merge queued. | <a href="https://github.com/milyin/prebindgen/pull/962">&#35;962</a> |
| Zenoh Config smoke | 🔴 Blocked | Kotlin launcher unavailable in worker sandbox. | <a href="https://github.com/milyin/prebindgen/issues/955">&#35;955</a> |
| Remaining authoring acceptance | 🟡 Open | Broader runtime acceptance remains. | <a href="https://github.com/milyin/prebindgen/issues/959">&#35;959</a> |

## Release

| Item | Status | Detail | Links |
| --- | --- | --- | --- |
| Pipeline replacement | 🟡 Incomplete | Capture verified; JNI and SDK runtime pending. | <a href="https://github.com/milyin/prebindgen/issues/955">&#35;955</a> |
| Performance | 🟡 Pending | Comparable end-to-end benchmarks required. | <a href="Release-0.6.0">Release criteria</a> |
| Adapter-author API | 🟡 Partial | Example merged; broader acceptance open. | <a href="https://github.com/milyin/prebindgen/issues/959">&#35;959</a> |

## Health

| Item | Status | Detail | Links |
| --- | --- | --- | --- |
| Activity observer | Stopped | Disabled pending safety review; configured cooldown 300 seconds. | — |
| Codex workers | 🟢 Updated | 6.2 Sol and Astra with xhigh reasoning. | — |
| Manager automation | 🟡 Paused | Manager and completion dispatch held at the safety gate. | — |
| Tooling activation | 🔴 Blocked | Unit checks passed; independent safety review did not. | — |

## Work log

<a href="Work-Log">Work log index</a>

Signed by hermes/gpt-6.1-sol-900k
