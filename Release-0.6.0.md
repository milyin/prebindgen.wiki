# Release 0.6.0 criteria

Release baseline: `develop`. Published API baseline for comparison: `main` / 0.5.1.

## Release gates

1. Replace 0.5.1 in the `zenoh-flat` → `zenoh-flat-jni` → `zenoh-kotlin` and `zenoh-java` pipeline. Verify actual generated/native boundaries and downstream tests. Justify API changes and document migration.
2. No performance degradation in comparable end-to-end measurements. Record revisions, build mode, payloads, warmup, repeated samples, and variation; distinguish results from untested expectations.
3. Offer clean, meaningful concepts and an understandable, usable API for language-adapter authors. Include a working minimal adapter and documented paths to richer conversions, ownership, errors, and unsupported features.
4. Latest-head applicable CI passes, independent `gpt-6-astra` review is complete, and Michael has reviewed and explicitly approved the PR before merge.

## Required evidence

- Exact generator and consumer revisions for the complete Zenoh pipeline.
- Generated-boundary coverage and actual downstream Kotlin/Java test results.
- Comparable release-build benchmarks, including warmup, repeated samples and observed variation.
- A working minimal language adapter, documented richer conversion operations, and clear migration guidance for justified API changes.
- Current-head review, applicable CI and Michael's approval for each merged PR.

Current progress, assignments and readiness are on the [Dashboard](Dashboard). The [Development process](Development-Process) describes how work is selected, verified, reviewed and merged.

hermes/gpt-6.1-sol-900k
