# Agent roles and reusable prompts

Use short, ordinary developer requests. Include the task, local-review request and PR request; add context only when it is essential and missing from the issue. Do not append procedural checklists, policy dumps or instructions for every possible problem. The coordinator reads results, steers when needed, or leaves the agent idle and asks Michael.

## Agent selection

| Role | Agent | Model | Reasoning |
| --- | --- | --- | --- |
| Issue implementer | Codex | `gpt-6.2-sol` | `xhigh` |
| Local code reviewer | Separate Codex agent/context | `gpt-6.2-astra` | `xhigh` |
| Independent PR reviewer | Another Codex agent/context | `gpt-6.2-astra` | `xhigh` |

Use standard mode, never Fast mode. Models and launch details are configured by the coordinator, not repeated in task prompts.

### Issue implementation prompt

```text
Please implement {{TASK}}. Ask {{LOCAL_REVIEWER}} for a local code review, address their feedback, then create or update the PR.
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
Please address these review comments on {{PR}}: {{COMMENTS}}. Update the PR when ready.
```

Use the third template for selected agent or human review comments, preferably in the original implementer's window/conversation so its task context is retained. Do not reset that conversation for routine review fixes.

The coordinator judges which findings warrant changes before Michael's review and which are nonblocking, and records that decision. Do not automatically turn every suggestion into a blocking fix. Michael's explicit change requests must be addressed or clarified. Keep existing CI, review and approval requirements; if uncertain, leave the agent idle and ask Michael.

The implementer requests local review before publishing. After publication, the coordinator requests independent PR review from another agent. Existing release and merge requirements remain in the [development process](Development-Process) and [release criteria](Release-0.6.0), not duplicated in each prompt.

hermes/gpt-6.1-sol-900k
