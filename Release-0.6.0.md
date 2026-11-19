# Release 0.6.0 criteria

Release baseline: `develop`. Published API baseline for comparison: `main` / 0.5.1.

## Compatibility boundary

- Fixed contracts: the external APIs of `zenoh-java`, `zenoh-kotlin` and Zenoh, including their user-visible behavior, error semantics and lifecycle guarantees.
- Adaptable implementation layers: `zenoh-flat`, `zenoh-flat-jni` and the SDK implementation code that calls them. Their APIs may and should change as necessary for the migration.
- Do **not** reproduce the exact old flat or generated JNI API, or require existing internal SDK callers to compile unchanged. Function placement, constructors, callback signatures and raw-handle helpers are internal migration choices, not release compatibility gates.
- Validate the migrated pipeline through the fixed Java/Kotlin user APIs against the coherent 0.5.1 production baseline. Differences in intermediate APIs identify implementation work; they are not external compatibility failures by themselves. An unavoidable change to a fixed external API requires Michael's explicit decision.

## Release gates

1. Replace 0.5.1 in the `zenoh-flat` → `zenoh-flat-jni` → `zenoh-kotlin` and `zenoh-java` pipeline while preserving the fixed external APIs above. Adapt the intermediate layers and SDK internals as needed, rather than reproducing the old generated API. Verify actual generated/native boundaries and downstream tests, and document the internal migration.
2. No performance degradation in comparable end-to-end measurements. Record revisions, build mode, payloads, warmup, repeated samples, and variation; distinguish results from untested expectations.
3. Offer clean, meaningful concepts and an understandable, usable API for language-adapter authors. Include a working minimal adapter and documented paths to richer conversions, ownership, errors, and unsupported features.
4. The implementer obtains local code-review acceptance before publishing the PR; the coordinator then requests a separate independent review of its exact published head from another agent/context. Use the [wiki agent/model policy and review template](Agent-Prompts). Latest-head applicable CI and independent PR review must pass before requesting Michael's review. Recheck queued PRs; failing CI returns them to agent work. Michael must then review and explicitly approve the current head before merge, with all gates checked again at merge time.

## Required evidence

- Exact generator and consumer revisions for the complete Zenoh pipeline.
- Generated-boundary coverage and actual downstream Kotlin/Java test results.
- Evidence that both SDKs retain their external APIs and observable behavior after any intermediate-layer and internal-caller changes. An unchanged generated API or a passing isolated Config fixture is not a substitute for downstream integration results.
- Comparable release-build benchmarks, including warmup, repeated samples and observed variation.
- A working minimal language adapter, documented richer conversion operations, and clear guidance for adapting intermediate APIs and SDK internals.
- Current-head review, applicable CI and Michael's approval for each merged PR.

Current progress, assignments and readiness are on the [Dashboard](Dashboard). The [Development process](Development-Process) describes how work is selected, verified, reviewed and merged.

hermes/gpt-6.1-sol-900k
