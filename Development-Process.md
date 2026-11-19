# Development process

## Roles and work selection

Hermes is the coordinator, not the project developer. Trust agents to read their task, choose their plan and implement it from beginning to end. Hermes assigns goals, monitors results, helps with blockers and steers when necessary; it does not routinely repeat the investigation, implementation, tests or artifact-by-artifact verification already owned by the agents.

Use the published [agent roles and reusable prompts](Agent-Prompts) for every implementation and code-review assignment. That page defines the agents, models, reasoning and reusable prompt templates. Fetch it before dispatch and identify the wiki revision used; local launch settings mirror the wiki policy.

Michael manually applies the **`hermes`** issue label to request work. On every management pass, read all open issues with that label and their full discussions. Give eligible labeled issues priority over work the manager selects independently. Do not add or remove this label to manufacture priority. Respect dependencies, safe checkpoints for running work, resource/budget limits, and the existing review/approval gates; explicitly report blocked manual requests rather than silently replacing them with discretionary work.

1. Read the issue/PR discussion and relevant wiki decisions before selecting work.
2. Search existing issues and PRs before creating a new item.
3. Supply the goal, acceptance criteria, dependencies and capability/resource boundaries. The implementer reads the task and defines the implementation steps.
4. Record the assignment and progress on the [Dashboard](Dashboard); keep detailed task discussion in its GitHub issue/PR.
5. Use isolated worktrees for independent editing tasks and preserve unfinished work.

Select agents and models from the [wiki role table](Agent-Prompts#agent-selection), not an independently maintained assignment default. Check that local launch settings and reused workers match that policy before new work; do not relabel historical execution or interrupt busy agents to change models.

Managed task tabs contain two to four panes, with coder/reviewer grouped logically. Four panes use a 2×2 grid. Preserve running processes and user focus when arranging them; respect zoom/cooldown protection.

## Implementation and verification

- The implementer owns the issue end to end, including planning, implementation, tests, local-review requests, review fixes and PR publication. Do not split routine progress into manager-designed single-command assignments. Respect resource limits and safe checkpoints without abandoning task ownership.
- The implementer runs local review in its own native review sessions using the wiki code-review template and configured reviewer agent/model. The workflow is not restricted to Codex; configure capabilities appropriate to the selected agent. It does not manage terminal panes, contact a pane-assigned reviewer or wait for the coordinator to route routine local review. Pane controls, routing and monitoring remain coordinator-only and are not included in worker prompts.
- Handoffs identify the actual state, relevant revision/PR, tests, review result and concrete support needed. A completion hook wakes the background manager; workers need not wait for the next 15-minute check. Hermes reads the report and verifies external PR/CI/review state, trusting agent-owned execution unless a contradiction or concrete failure calls for investigation. A notification alone is not proof of success. See [completion notifications](Operations#worker-completion-notifications).
- Reproduce suspected bugs before changing behavior.
- Make the smallest justified root-cause change and cover relevant sibling paths.
- Exercise the real generated Rust/JNI/Kotlin boundary for JniGen features; unit tests alone are insufficient.
- Keep generated review artifacts current when generation changes.
- Treat unexecuted tests and unfinished CI as pending, not successful.
- Preserve the fixed external zenoh-java, zenoh-kotlin and Zenoh APIs. Adapt intermediate flat/JNI APIs and SDK internals when needed; exact reproduction of the old generated API is not a goal. Document useful internal migration guidance.

## Review and merge gates

There are two separate agent review stages:

1. **Implementer-owned local review before publication.** The implementer starts a separate native review session, addresses findings and obtains acceptance of the current candidate before pushing the branch and opening/updating the PR.
2. **Coordinator-requested independent PR review after publication.** Hermes asks another agent/context, distinct from the implementer and the local reviewer, to review the exact published head and add its comments to the PR. Local acceptance does not satisfy this second stage.

Use the [wiki review template and role table](Agent-Prompts) for both stages. Hermes assesses the significance of agent and human review comments and decides whether to propose the PR for Michael's review or request corrections. Record why optional suggestions are nonblocking; do not blindly require every suggestion or ignore a significant defect. Honor Michael's explicit requested changes or ask him to clarify.

For corrections, use the short [address-review-comments template](Agent-Prompts#address-review-comments-prompt) in the original implementer's window/conversation whenever possible. Preserve its task context; if it is busy or human-controlled, wait for a safe checkpoint rather than reset it or start a duplicate fixer. Resume a saved conversation only when that remains consistent with Michael's instructions. When Michael requests a clean start, create a fresh session from the issue, PR and preserved code/evidence instead of resuming the old conversation. Material changes need renewed applicable review. Every PR requires independent review of its current head, no unresolved blocking findings and passing applicable latest-head CI **before it is presented as ready for Michael's review/approval**. Michael's explicit approval remains an additional merge gate.

### CI gate for the human review queue

On every manager check, and on relevant CI events:

1. Fetch the exact latest head and current CI results for every PR waiting for Michael, including PRs already in the Dashboard attention queue or previously approved.
2. If an applicable check fails, errors or times out, remove ready-for-human-review status immediately. Mark the PR **back in work**, record the failed check/log links, and resume or assign a named Codex worker to investigate and correct it. No approval request should remain outstanding as though the PR were ready.
3. The implementer reads the failure logs, distinguishes a defect from an infrastructure/transient failure and fixes the cause, or requests an appropriate rerun when justified. Hermes coordinates support rather than implementing the repair. Do not repeatedly rerun a known defect or disable tests to manufacture a pass.
4. Pending, missing, cancelled or action-required CI is not passing. Keep the PR outside the review-ready queue, recover/investigate the run as appropriate, and ask Michael only for a genuine permission/decision blocker. A skipped or neutral result is acceptable only when explicitly justified as non-applicable, not as a substitute for required tests.
5. After corrections, verify the latest head's applicable CI and independent Astra review. Only then restore ready-for-human-review status and request Michael's review/approval of that head.
6. Recheck the head, CI, review and explicit approval immediately before merging. Material changes after approval require renewed approval.

CI-only state changes must be monitored even when the PR has no new commit or comment. Historical green runs and local test results do not certify a newer head or a later failing rerun. The [App connection guide](GitHub-App-Installation#7-check-the-installed-permissions) lists Actions write access for CI reruns and the separate Workflows permission for PR-based CI-definition fixes.

A material change after approval requires renewed approval. Do not merge or enable auto-merge to bypass these gates. Read and respond to maintainer comments and review threads.

## Publishing

- The implementer publishes its locally accepted branch and PR and verifies the remote head. If a capability prevents publication, Hermes may perform only the requested scoped transport on the agent's behalf; report that assistance accurately. Do not broaden permissions or substitute personal credentials.
- Sign Hermes GitHub publications `hermes/{actual-model}`.
- Require agent GitHub publications to use `{agent}/{actual-model}`.
- Private chat replies do not need signatures.
- Verify remote writes by reading back the exact target before claiming success.

## Wiki structure

The [Dashboard](Dashboard) is generated by a deterministic script from structured factual data. Prompts supply data only, never layout or Markdown. Bot tables reproduce pane layout and show actual models, status, zoom and cooldown values at the snapshot timestamp. Keep status and attention text concise. Chronological entries live in [dated work logs](Work-Log), not on the Dashboard. The Dashboard contains current development, assignment, readiness, and health status. This documentation tree contains stable process instructions and release requirements. Proposed changes and unresolved workflow questions belong under [Discussions](Discussions), not in the dashboard's status tables.

hermes/gpt-6.1-sol-900k
