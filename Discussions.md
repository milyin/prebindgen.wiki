# Discussions

These are proposals/questions, not approved process changes. Current progress and assignments are on the [Dashboard](Dashboard).

## Reusing verification evidence

**Question:** Which previously verified baseline artifacts and test results may be reused, and which revision or environment changes invalidate them?

**Proposal:** Record tested revisions, toolchains, generation inputs and relevant environment changes. Reuse baseline evidence only while those inputs remain applicable; avoid repeating full builds solely because a new agent joined.

**Decision needed:** Agree on the evidence-invalidation criteria, especially for downstream JNI/JVM integration and performance comparisons.

## Worktree and build-artifact retention

**Question:** When can old worktrees and build outputs be reclaimed?

**Proposal:** Inventory branch/PR state, uncommitted changes, ongoing processes and review/benchmark evidence before cleanup. Retain unfinished source and required evidence; reclaim only artifacts proven disposable.

**Decision needed:** Choose a retention policy and any evidence that must be archived before cleanup.

## Cheaper models for bounded administrative work

**Question:** Which administrative tasks are simple enough to move away from the default implementation model?

**Proposal:** Keep deterministic monitoring token-free. Consider a smaller model only for tightly scoped summaries or mechanical triage, retaining the required default for substantive implementation and Astra for PR review.

**Decision needed:** Identify suitable tasks and the quality checks required before expanding their use.

## Tooling deployment follow-up

**Status:** Activation is held at independent safety review; manager and completion dispatch remain paused.

**Proposal:** Narrow privileged tooling boundaries before the next activation attempt rather than repeatedly extending the same repair cycle. Keep existing conversations, work and review evidence intact.

**Decision needed:** Prefer a smaller control surface or authorize another bounded repair cycle. Passing unit checks alone does not clear the independent review gate.

## Identity separation

Michael plans separate GitHub App identities for Hermes and Codex agents. Until that setup is ready, the [publishing signatures](Development-Process#publishing) distinguish agent-authored messages on the shared account.

hermes/gpt-6.1-sol-900k
