# Install the milyin-hermes GitHub App

## Purpose and scope

`milyin-hermes` is Michael's account-wide Hermes bot identity and task-entry service. It is **not a prebindgen-specific App**. The first enabled project is `milyin/prebindgen`; additional repositories can be enabled later without registering a new bot.

The homepage is the account, not a project repository:

https://github.com/milyin

Authenticate as the App installation so actions use the bot identity instead of Michael's personal identity. Repository selection controls access; the homepage does not grant access to repositories. Project-specific routing, worktrees, policies and approval queues remain separate.

## 1. Register the App

Open [New GitHub App](https://github.com/settings/apps/new) under Michael's account.

### Basic information

| Field | Value |
| --- | --- |
| GitHub App name | `milyin-hermes` |
| Description | `Hermes automation for Michael's GitHub account: issues, pull requests, code, CI follow-up, and task delegation through mentions.` |
| Homepage URL | `https://github.com/milyin` |

### Identifying and authorizing users

| Field | Setting |
| --- | --- |
| Callback URL | Empty |
| Expire user authorization tokens | Leave enabled; unused by installation authentication |
| Request user authorization (OAuth) during installation | Disabled |
| Enable Device Flow | Disabled |

The bot should act as its installation, not request a user token that attributes actions to Michael. A Client Secret is not needed for installation-token authentication.

### Post installation

Leave Setup URL empty and Redirect on update disabled. No browser onboarding flow is required.

### Webhook during initial registration

Leave Active disabled until a real receiver or relay endpoint and secret are configured. Do not enter a placeholder URL. Registration/authentication can be completed first, but mention-triggered task execution requires the event-handling integration described below.

## 2. Repository permissions

Use these permissions for the issue/PR/code and CI-repair role:

| Permission | Access | Purpose |
| --- | --- | --- |
| Actions | **Read and write** | Read runs/jobs/logs and rerun failed workflows/jobs. Read-only access cannot perform the requested reruns. |
| Checks | **Read-only** | Inspect check results from CI providers. The bot must not manufacture passing checks. |
| Commit statuses | **Read-only** | Inspect status contexts used by CI integrations. |
| Contents | **Read and write** | Read code, create branches, and push fixes. |
| Issues | **Read and write** | Read/triage/create/update issues and post comments. |
| Pull requests | **Read and write** | Create/update PRs, review, and discuss changes. |
| Workflows | **Write** (the UI may label this Read and write) | Permit PR-based fixes to files under `.github/workflows`; this is separate from the Actions permission. |
| Metadata | **Read-only** | Mandatory repository metadata access. |

Leave unrelated repository, organization and account permissions at No access. Do not request Administration, secrets management or branch-protection bypass for this role.

Actions write is for legitimate CI recovery, not deleting evidence or repeatedly rerunning a reproducible code defect. Changes to CI definitions must fix the cause; do not disable tests, weaken required checks or change protection rules just to make a PR green.

Permissions alone do not enforce the human-approval policy: write-capable tokens may be capable of merging. Keep the manager's explicit human-approval gate and applicable repository protections in place.

## 3. Installation visibility and repository selection

Select **Only on this account** initially. This permits use across Michael's account; it does not mean the implementation is limited to one project.

After Create GitHub App, choose Install App and install on Michael's account. Select **Only select repositories**, initially `prebindgen`, to keep the initial grant narrow. Later, add intended repositories to the installation and configure their project routing explicitly. Choosing a broader homepage is not a substitute for granting repository access.

Installing directly into a different owner's account or an organization would require changing App visibility and obtaining that owner's installation approval.

## 4. Private key and installation authentication

Generate a private key in the App's credentials/private-key settings. Keep the PEM and any webhook secret in secure credential storage, not in repository configuration or documentation.

The authentication integration needs the App ID, installation ID and private key. It should mint and refresh short-lived installation tokens and scope work to the intended repository. Do not replace Michael's global personal `gh` login or silently fall back to personal credentials when App authentication fails.

Verify the bot identity on a real API write and on a test branch push before switching production publications to it. Verify wiki Git authentication separately; do not assume the normal repository permission also certifies the wiki path.

## 5. Enable mentions and CI events

Once the receiver is configured:

1. Enable Active and enter the real HTTPS receiver/relay URL.
2. Set a generated webhook secret and keep SSL verification enabled.
3. Subscribe to the relevant events:
   - **Issue comment** (`issue_comment`): issue comments and ordinary PR comments.
   - **Pull request review comment** (`pull_request_review_comment`): inline PR review comments.
   - **Pull request review** (`pull_request_review`): submitted review bodies.
   - **Pull request** (`pull_request`): PR/head changes.
   - **Workflow run** (`workflow_run`): GitHub Actions state changes.
   - **Check run**, **Check suite**, and **Status** (`check_run`, `check_suite`, `status`): other check/status changes where applicable.
4. Validate signatures and accept task commands only from the explicitly authorized owner/users.
5. Verify the actual bot mention syntax after registration; route commands to the repository/project that produced the event rather than hard-coding prebindgen.
6. Ignore bot-generated commands and deduplicate deliveries/comment edits before spending model tokens or starting work.
7. Acknowledge accepted tasks, keep a durable assignment, run workers in named Herdr tabs, and report results on the originating issue/PR.

A webhook event is a notification, not proof that a PR is currently ready. Read back its latest head and current checks before taking a review/merge decision. The periodic manager remains a reconciliation path if a webhook is delayed or missed.

## 6. CI-before-human-review procedure

The bot follows the [development procedure](Development-Process#ci-gate-for-the-human-review-queue):

1. Before requesting Michael's review/approval, verify applicable CI and independent agent review on the exact latest head.
2. Recheck every PR already waiting for Michael on each management pass and relevant CI event.
3. If CI fails, remove ready-for-human-review status, record the failed checks and return the PR to a named worker for log inspection, correction and fresh CI.
4. Pending or missing CI remains outside the ready queue; it is not a pass.
5. Restore the PR to Michael's queue only after the latest head satisfies CI and review gates. Recheck again immediately before merge; Michael's explicit approval is still required.

## 7. Acceptance checks before production use

- A comment and a branch push are attributed to `milyin-hermes`, not Michael.
- A mention from Michael in an enabled repository queues exactly one task and receives a response under the bot identity.
- An unauthorized author's mention does not start work.
- A CI-only change on the same PR head is detected even without a new commit/comment.
- A failed queued PR returns to agent work; pending/failed CI never appears as ready for human approval.
- The bot can read failed logs and rerun an appropriate failed job/workflow using its own installation token.
- Adding another selected repository requires configuration/access changes, not a new App or a prebindgen-specific identity.

## GitHub references

- [Register a GitHub App](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/registering-a-github-app)
- [Choose App permissions](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/choosing-permissions-for-a-github-app)
- [Authenticate as an installation](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-as-a-github-app-installation)
- [Workflow run API, including failed-job reruns](https://docs.github.com/en/rest/actions/workflow-runs#re-run-failed-jobs-from-a-workflow-run)
- [Webhook events and payloads](https://docs.github.com/en/webhooks/webhook-events-and-payloads)

hermes/gpt-6.1-sol-900k
