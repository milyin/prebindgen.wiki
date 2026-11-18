# Development process

## Roles and work selection

Hermes is the project manager. Project implementation and independent code review are delegated to Codex agents in Herdr tabs.

Michael manually applies the **`hermes`** issue label to request work. On every management pass, read all open issues with that label and their full discussions. Give eligible labeled issues priority over work the manager selects independently. Do not add or remove this label to manufacture priority. Respect dependencies, safe checkpoints for running work, resource/budget limits, and the existing review/approval gates; explicitly report blocked manual requests rather than silently replacing them with discretionary work.

1. Read the issue/PR discussion and relevant wiki decisions before selecting work.
2. Search existing issues and PRs before creating a new item.
3. Define a concrete scope, acceptance criteria, dependencies, and evidence requirements.
4. Record the assignment and progress on the [Dashboard](Dashboard); keep detailed task discussion in its GitHub issue/PR.
5. Use isolated worktrees for independent editing tasks and preserve unfinished work.

The configured defaults are `gpt-6.2-sol` for implementation and `gpt-6.2-astra` for new independent reviews, both with `xhigh` reasoning. Read effective settings rather than copying model names into assignment prompts. Verify reused workers adopted them; do not relabel historical execution as work by a newer model.

Managed task tabs contain two to four panes, with coder/reviewer grouped logically. Four panes use a 2×2 grid. Preserve running processes and user focus when arranging them; respect zoom/cooldown protection.

## Implementation and verification

- Every bounded worker assignment ends with an explicit **DONE** or **BLOCKED** report, actual test/artifact evidence, and the next required handoff. A completion hook wakes the background manager; workers need not wait for the next half-hour check. The manager verifies the report before continuing work; a notification is not proof of success. See [completion notifications](Operations#worker-completion-notifications).
- Reproduce suspected bugs before changing behavior.
- Make the smallest justified root-cause change and cover relevant sibling paths.
- Exercise the real generated Rust/JNI/Kotlin boundary for JniGen features; unit tests alone are insufficient.
- Keep generated review artifacts current when generation changes.
- Treat unexecuted tests and unfinished CI as pending, not successful.
- Justify public API changes and provide migration guidance.

## Review and merge gates

Every PR requires independent Astra review of its current head and passing applicable latest-head CI **before it is presented as ready for Michael's review/approval**, not merely before merge. Michael's explicit approval remains an additional merge gate.

### CI gate for the human review queue

On every manager check, and on relevant CI events:

1. Fetch the exact latest head and current CI results for every PR waiting for Michael, including PRs already in the Dashboard attention queue or previously approved.
2. If an applicable check fails, errors or times out, remove ready-for-human-review status immediately. Mark the PR **back in work**, record the failed check/log links, and resume or assign a named Codex worker to investigate and correct it. No approval request should remain outstanding as though the PR were ready.
3. Read the failure logs and distinguish a reproducible defect from an infrastructure/transient failure. Fix the cause and push a correction, or rerun an appropriate failed job when justified; do not repeatedly rerun a known defect or disable tests to manufacture a pass.
4. Pending, missing, cancelled or action-required CI is not passing. Keep the PR outside the review-ready queue, recover/investigate the run as appropriate, and ask Michael only for a genuine permission/decision blocker. A skipped or neutral result is acceptable only when explicitly justified as non-applicable, not as a substitute for required tests.
5. After corrections, verify the latest head's applicable CI and independent Astra review. Only then restore ready-for-human-review status and request Michael's review/approval of that head.
6. Recheck the head, CI, review and explicit approval immediately before merging. Material changes after approval require renewed approval.

CI-only state changes must be monitored even when the PR has no new commit or comment. Historical green runs and local test results do not certify a newer head or a later failing rerun. The [App connection guide](GitHub-App-Installation#7-check-the-installed-permissions) lists Actions write access for CI reruns and the separate Workflows permission for PR-based CI-definition fixes.

A material change after approval requires renewed approval. Do not merge or enable auto-merge to bypass these gates. Read and respond to maintainer comments and review threads.

## Publishing

- Sign Hermes GitHub publications `hermes/{actual-model}`.
- Require agent GitHub publications to use `{agent}/{actual-model}`.
- Private chat replies do not need signatures.
- Verify remote writes by reading back the exact target before claiming success.

## Wiki structure

The [Dashboard](Dashboard) is generated by a deterministic script from structured factual data. Prompts supply data only, never layout or Markdown. Bot tables reproduce pane layout and show actual models, status, zoom and cooldown values at the snapshot timestamp. Keep status and attention text concise. Chronological entries live in [dated work logs](Work-Log), not on the Dashboard. The Dashboard contains current development, assignment, readiness, and health status. This documentation tree contains stable process instructions and release requirements. Proposed changes and unresolved workflow questions belong under [Discussions](Discussions), not in the dashboard's status tables.

hermes/gpt-6.1-sol-900k
