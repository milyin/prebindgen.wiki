# Operations

## Current health

- GitHub repository access and wiki cloning, pushing, and remote read-back are verified.
- Herdr is available and the manager can start and monitor Codex workers in dedicated tabs without taking the user's focus.
- The configured Discord bot authenticates and the dedicated `prebindgen` project channel has been created and verified.
- Storage pressure: warning on the system volume; the project volume has working capacity. No cleanup has been performed. Audit build artifacts before deleting anything.
- Compute/memory: constrained for simultaneous native/JVM builds. Prefer serialized heavy builds and bounded agent concurrency.
- Toolchain: Rust/Cargo and JVM/Gradle tools are present; downstream build compatibility has not yet been exercised.

## Monitoring policy

Check every half hour. Prefer cheap deterministic checks; wake the manager model for changed state, completed or blocked workers, new maintainer feedback, health threshold crossings, and useful final-budget-window work. Avoid duplicate jobs, overlapping manager ticks and repetitive notifications.

The half-hour timer is active in a dedicated Herdr tab. It remains running independently of the initiating terminal chat while that Herdr session and machine remain available. Token-free live collection and threshold/fingerprint helper checks passed; the first scheduled model-based management turn has not yet run. It is not installed as a boot service.

The manager tracks GitHub issues/PRs and wiki updates, agent progress, resource health and available model budget. It reports meaningful changes and blockers in the project Discord channel and keeps the plan current.

Private allowance/account information stays in private operational records. Public health is limited to general status and relevant impact. Never publish hostname, network address, local account names or filesystem paths, credentials, internal account IDs or other identifying infrastructure details.

## Communication and approval

- This wiki: plan, assignments, decisions, progress and sanitized health.
- Issues/PRs: work-specific discussion, review and approval.
- Dedicated Discord project channel: manager updates, questions and alerts.
- Terminal chat: direct instructions and discussion.

Only Michael can approve a PR for merge. Required Astra review and passing latest-head CI remain additional gates. No billing changes or rate-limit-reset redemption without explicit permission.

## Workflow improvements to discuss

1. Keep periodic collection token-free and perform model-based management only when state changes or a budget-window milestone requires a decision.
2. Reuse verified baseline artifacts and serialize expensive tests; repeat them when the tested revision or relevant environment changes, not merely because a new agent started.
3. Audit old worktrees and build outputs before cleanup; retain unfinished source and relevant review evidence.

Updated November 17, 2026.

hermes/gpt-6.1-sol-900k
