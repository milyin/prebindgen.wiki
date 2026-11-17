# Release 0.6.0

Release baseline: `develop`. Published API baseline for comparison: `main` / 0.5.1.

## Release gates

1. Replace 0.5.1 in the `zenoh-flat` → `zenoh-flat-jni` → `zenoh-kotlin` and `zenoh-java` pipeline. Verify actual generated/native boundaries and downstream tests. Justify API changes and document migration.
2. No performance degradation in comparable end-to-end measurements. Record revisions, build mode, payloads, warmup, repeated samples, and variation; distinguish results from untested expectations.
3. Offer clean, meaningful concepts and an understandable, usable API for language-adapter authors. Include a working minimal adapter and documented paths to richer conversions, ownership, errors, and unsupported features.
4. Latest-head applicable CI passes, independent `gpt-6-astra` review is complete, and Michael has reviewed and explicitly approved the PR before merge.

## Initial work plan

| Priority | Work | State / owner | Evidence / next action |
| --- | --- | --- | --- |
| P0 | Establish integration and performance baseline against 0.5.1 | Planned / unassigned | Inventory existing consumer migration work and benchmark scripts before scheduling builds. |
| P0 | Complete Result output composition | Merge held: reproduce Astra finding / `codex/gpt-6.1-sol` assignment in progress | [PR #957](https://github.com/milyin/prebindgen/pull/957), head `dbe0a2e78e550760e5ba16bc7b5b090478739ede`; Michael approved and six current CI checks pass. Astra review reported a potential P2 reference-valued-error message-mapper regression, not yet compiled as a new reproducer. Existing targeted tests passed. Reproduce first, then fix and re-review if confirmed; material changes require renewed approval. |
| P0 | Reconcile declaration-codec API proposal with current implementation | Ready for assignment / Hermes | Converted [PR #902](https://github.com/milyin/prebindgen/pull/902) into [issue #959](https://github.com/milyin/prebindgen/issues/959). [PR #903](https://github.com/milyin/prebindgen/pull/903) already implemented the four-required-operation reduction; investigate remaining gaps rather than repeat it. |
| P1 | Restore supported examples and verify real consumers | Existing backlog / unassigned | [Issue #955](https://github.com/milyin/prebindgen/issues/955); read full discussion and establish release scope. |
| P1 | Adapter-author documentation and source/callback ownership | Existing backlog / unassigned | [Issue #953](https://github.com/milyin/prebindgen/issues/953); audit current documentation against the supported API. |
| P1 | JNI runtime lookup optimization | Existing backlog / unassigned | [Issue #958](https://github.com/milyin/prebindgen/issues/958); evaluate against release performance gate. |

The remaining issue backlog is not yet classified as a release requirement. Assignments above do not claim implementation or test completion.

## Process

- Hermes manages work through Codex agents in Herdr tabs. Default implementation model: `gpt-6.1-sol`, reasoning `xhigh`; simpler models only for clearly simpler tasks.
- Every PR receives independent `gpt-6-astra` review of the current head. No automatic merge and no substitute for Michael's approval.
- Preserve unfinished work. Isolate concurrent edits and serialize memory-heavy builds where needed.
- Keep concrete tasks in GitHub issues; keep this page synchronized with assignments, evidence and blockers. Read Michael's comments on issues, PRs and the wiki.
- GitHub updates identify the publishing agent/model. Chat replies do not need signatures. Separate GitHub App identities are planned; currently shared-account signatures distinguish agent publications.
- Propose workflow improvements for discussion. Do not spend tokens merely to exhaust an allowance.

## Operations

See [Operations](Operations) for sanitized system health, monitoring, and communication policy.

Updated November 17, 2026.

hermes/gpt-6.1-sol-900k
