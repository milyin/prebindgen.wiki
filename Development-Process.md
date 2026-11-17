# Development process

## Roles and work selection

Hermes is the project manager. Project implementation and independent code review are delegated to Codex agents in Herdr tabs.

1. Read the issue/PR discussion and relevant wiki decisions before selecting work.
2. Search existing issues and PRs before creating a new item.
3. Define a concrete scope, acceptance criteria, dependencies, and evidence requirements.
4. Record the assignment and progress on the [Dashboard](Dashboard); keep detailed task discussion in its GitHub issue/PR.
5. Use isolated worktrees for independent editing tasks and preserve unfinished work.

The default implementation model is `gpt-6.1-sol` with `xhigh` reasoning. A simpler model may be used for a demonstrably simpler task.

## Implementation and verification

- Reproduce suspected bugs before changing behavior.
- Make the smallest justified root-cause change and cover relevant sibling paths.
- Exercise the real generated Rust/JNI/Kotlin boundary for JniGen features; unit tests alone are insufficient.
- Keep generated review artifacts current when generation changes.
- Treat unexecuted tests and unfinished CI as pending, not successful.
- Justify public API changes and provide migration guidance.

## Review and merge gates

Every PR requires independent `gpt-6-astra` review of its current head, passing applicable latest-head CI, and Michael's review and explicit approval before merge.

A material change after approval requires renewed approval. Do not merge or enable auto-merge to bypass these gates. Read and respond to maintainer comments and review threads.

## Publishing

- Sign Hermes GitHub publications `hermes/{actual-model}`.
- Require agent GitHub publications to use `{agent}/{actual-model}`.
- Private chat replies do not need signatures.
- Verify remote writes by reading back the exact target before claiming success.

## Wiki structure

The [Dashboard](Dashboard) contains current development, assignment, readiness, and health status. This documentation tree contains stable process instructions and release requirements. Proposed changes and unresolved workflow questions belong under [Discussions](Discussions), not in the dashboard's status tables.

hermes/gpt-6.1-sol-900k
