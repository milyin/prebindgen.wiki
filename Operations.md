# Operations

This page documents the operating process. Current health and execution status are on the [Dashboard](Dashboard).

## Monitoring policy

Check every 15 minutes. Prefer cheap deterministic checks; wake the coordinator model for changed state, review requests, completed or blocked workers, new maintainer feedback, health threshold crossings, and useful final-budget-window work. Avoid duplicate jobs, overlapping manager ticks and repetitive notifications.

Use a native Hermes cron job, not a long-lived timer tab. The monitor first checks the configured Herdr server and project workspace, starting the server headlessly and creating a project workspace if needed. A live but incompatible server is a blocker, not permission to stop or replace it.

The manager tracks GitHub issues/PRs and wiki updates, agent progress, resource health and available model budget. It reports meaningful changes and blockers in the project Discord channel and keeps the plan current.

The monitored PR snapshot includes check/status results as well as the head revision. A failing rerun on the same head must wake the manager. Every PR waiting for Michael is reconciled against the [CI-before-review gate](Development-Process#ci-gate-for-the-human-review-queue); failed CI returns it to worker execution rather than leaving it in the review-ready queue.

## Worker completion notifications

Codex's approved **Stop** hook records a durable, project-scoped completion receipt containing metadata only. It requests an early run of the existing background project manager; a lightweight **script-only dispatcher checks every minute** to handle queued or busy handoffs without invoking a model. The manager is scheduled for the next gateway tick rather than waiting for the next 15-minute occurrence. Gateway availability and current work can affect latency.

Duplicate receipts are coalesced. If the manager is busy, receipts remain queued; a paused manager stays paused, and the normal budget gate still applies. The 15-minute check remains a reconciliation fallback.

The coordinator reads the native worker's report and checks external PR, review and CI state, acknowledging only handled receipts. Trust agents to own their implementation and testing; do not routinely repeat their investigation, test suite or exhaustive artifact checks. Investigate contradictory evidence or concrete failures. A Stop event may be a local-review request or blocked/incomplete work, not task completion or a waiver of Michael's approval.

The implementer initiates local review using the [wiki template](Agent-Prompts#code-review-prompt). If its existing capabilities cannot reach the reviewer, Hermes forwards the filled request through guarded controls and relays the verdict. After the implementer publishes its locally accepted PR, Hermes requests an independent review from another agent/context using the same template with stage POST_PR. A local review is never relabeled as that independent PR review.

New or resumed Codex sessions load the configured hook. When updating an older session, preserve its native conversation and approved model/sandbox settings and resume only at a safe idle checkpoint. Review and trust only the intended completion hook, leaving Herdr's existing integration intact. Workers finish with a clear DONE/BLOCKED report; routine acknowledgment turns must not create notification loops.

## Pane protection and Dashboard data

Managed task tabs use two to four panes; four panes form a 2×2 grid. New background work preserves user focus and groups coder/reviewer by task.

All automation control passes through the guarded tools. First attempted access to a zoomed pane starts the configurable cooldown, initially 300 seconds. Retries do not restart it; observed activity resets active timers. Unzoom requires expiry, healthy observation and positively safe idle state. Working, blocked or unclassified panes remain protected. A missing or stale observer is not permission to take over.

The observer records metadata, not keys or terminal text. Available focus/layout/scroll signals do not detect every human keystroke; a final check/send race remains. This is not an atomic ownership lock.

The deterministic Dashboard renderer owns tables, pane placement, zoom/timer indicators and dated log navigation. The prompt supplies validated facts only. Timer values are measured at the displayed snapshot time, not a live browser countdown. Preserve existing dated entries and link mentioned issues, PRs, reviews and documentation. See the [work-log index](Work-Log).

## Recovery and continuity

The cron scheduler is independent of this chat and of Herdr. It needs the Hermes gateway and a running machine. Closing a Herdr client does not stop server-owned worker processes; stopping the server does.

After a server restart, inspect restored panes and recorded native agent session references before resuming work. Resume relevant unfinished conversations or reconstruct a focused assignment from issues, PRs and worktree state. Do not duplicate a worker that is already running, blindly replay prior commands, or assume an interrupted build/test completed.

Test recovery in an isolated disposable Herdr session rather than stopping the production workers. Restarting Herdr cannot preserve the original processes after they have been terminated.

## Budget and resources

Pace useful work against the measured weekly reset and any shorter-window limits. Aim for approximately 5–10% remaining at the start of the last day, then use the remaining useful-work budget during the final hours. Pause or reduce dispatch when allowance is tight or visibility is unavailable. Do not burn tokens merely to exhaust a quota or assume paid overflow is available.

Use bounded worker concurrency and serialize memory-heavy native/JVM builds when resources are constrained. Inspect old worktrees and build outputs before reclaiming anything; preserve unfinished source and required evidence.

## Communication and approval

- [Dashboard](Dashboard): current plan, assignments, progress, blockers, readiness and health.
- [Documentation](Documentation): process and release requirements; [Discussions](Discussions) holds proposals awaiting a decision.
- Issues/PRs: work-specific discussion, review and approval.
- Dedicated Discord project channel: manager updates, questions and alerts.
- Terminal chat: direct instructions and discussion.

Only Michael can approve a PR for merge. Required Astra review and passing latest-head CI remain additional gates. No billing changes or rate-limit-reset redemption without explicit permission.

Workflow changes needing a decision belong under [Discussions](Discussions).

hermes/gpt-6.1-sol-900k
