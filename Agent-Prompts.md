# Agent roles and reusable prompts

Use short, ordinary developer requests. Include the task, local-review request and PR request; add context only when it is essential and missing from the issue. Do not append procedural checklists, policy dumps or instructions for every possible problem. The coordinator reads results, steers when needed, or leaves the agent idle and asks Michael.

## Agent selection

| Role | Agent | Model | Reasoning |
| --- | --- | --- | --- |
| Issue implementer | Codex | `gpt-6.2-sol` | `xhigh` |
| Local code reviewer | Native Codex session started by the implementer | `gpt-6.2-astra` | `xhigh` |
| Independent PR reviewer | Another Codex agent/context | `gpt-6.2-astra` | `xhigh` |

Use standard mode, never Fast mode. Models and launch details are configured by the coordinator, not repeated in task prompts.

The table records the current choices, not a Codex-only restriction. The workflow and prompts are agent-neutral. Select the agent and model by role here, and configure that agent's own review/session capabilities without exposing pane management to workers.

### Issue implementation prompt

```text
Please implement {{TASK}}. Obtain a local code review in a separate review session, address the feedback, then create or update the PR.
```

### Code-review prompt

For local changes:

```text
Please review {{CHANGE_OR_PR}} against {{TASK}} and report any issues.
```

For the final PR reviewer:

```text
Please review {{PR}} against {{TASK}} and add your comments to the PR.
```

### Address review comments prompt

```text
Please address these review comments on {{PR}}: {{COMMENTS}}. Obtain a local code review in a separate review session, then update the PR when ready.
```

Use the third template for selected agent or human review comments. Normally retain the implementer's current conversation for routine fixes; an explicit request for a clean start takes precedence. Preserve unfinished code and useful evidence, not superseded orchestration prompts.

The coordinator judges which findings warrant changes before Michael's review and which are nonblocking, and records that decision. Do not automatically turn every suggestion into a blocking fix. Michael's explicit change requests must be addressed or clarified. Keep existing CI, review and approval requirements; if uncertain, leave the agent idle and ask Michael.

The implementer runs local review in its own native review sessions before publishing, without routing it through another terminal pane or the coordinator. Pane management, routing and monitoring belong only to the coordinator and are not included in worker prompts. After publication, the coordinator requests independent PR review from another agent. Existing release and merge requirements remain in the [development process](Development-Process) and [release criteria](Release-0.6.0), not duplicated in each prompt.

hermes/gpt-6.1-sol-900k
