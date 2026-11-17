# Connect your existing milyin-hermes App

Start here after creating and installing `milyin-hermes`. The completed registration steps have been removed; numbering continues from step 4.

**Your immediate goal:** let Hermes and its Codex workers use the App's GitHub identity instead of your personal identity. Both will share this bot identity for now; their message signatures will distinguish them.

The App is account-wide, with homepage `https://github.com/milyin`. The first project is `prebindgen`, but additional repositories can be enabled later.

**Mentions are deferred.** Leave webhook Active disabled. You do not need a webhook URL, receiver, relay, callback URL or Client Secret for this phase. The existing periodic manager can continue checking issues, PRs and CI without webhooks.

## 4. Download a private key

Do this in your browser:

1. Open GitHub **Settings → Developer settings → GitHub Apps**.
2. Click **Edit** next to `milyin-hermes`.
3. Open **Credentials → Key pairs → New key**. If your settings show a **Private keys** section instead, use **Generate a private key** there.
4. GitHub downloads a `.pem` file. Keep that file; GitHub does not retain a downloadable copy of the private key.

If you already downloaded this App's key, use that file instead of generating another one. Do not paste its contents into chat or upload it to the repository.

## 5. Put the key on the computer running Hermes

The key must be available to the computer where Hermes and the Codex workers run. Downloading it on a different computer where you use your browser is not enough.

Copy the PEM there using your normal secure file-transfer method. Then run the following on the **Hermes computer**, replacing `/path/to/downloaded-key.pem` with the actual location of the copied file:

```sh
install -d -m 700 "$HOME/.config/milyin-hermes"
install -m 600 /path/to/downloaded-key.pem "$HOME/.config/milyin-hermes/private-key.pem"
```

These commands create a private directory and install a copy readable only by your account. They do not print the key. Keep it outside every Git repository.

If you are unsure how to transfer the file, ask Hermes for help before copying anything. Do not send the key through this chat as a substitute.

## 6. Give Hermes the App ID and the key's location

On the App's GitHub settings page, copy **App ID**, not Client ID. The App ID is not a secret.

Send Hermes a private chat message containing only:

```text
App ID: <the number shown in GitHub>
Private-key file: <the path on the Hermes computer>
```

Send the file path, **not the PEM contents**. You do not need to find the installation ID or manually generate a token; Hermes can discover the installation after authenticating with the App ID and key.

## 7. Check the installed permissions

In the App settings, open **Permissions & events** and check the repository permissions below. If they already match, leave them unchanged.

| Permission | Access |
| --- | --- |
| Actions | Read and write — includes rerunning failed CI jobs/workflows |
| Checks | Read-only |
| Commit statuses | Read-only |
| Contents | Read and write — branch/code pushes |
| Issues | Read and write |
| Pull requests | Read and write |
| Workflows | Write — needed for fixes to `.github/workflows` files |
| Metadata | Read-only |

Keep unrelated permissions at No access. If you change the permissions and GitHub requests approval for the installed App, approve the new grant for the intended repositories. Confirm that the installation includes `prebindgen`; add other repositories only when you want the bot to work there.

## 8. Let Hermes configure and verify the connection

After step 6, Hermes handles the technical setup. You do **not** need to write JWT/token scripts or run `gh auth login` as the bot.

Hermes will:

- Authenticate using the local key, discover the installation, and obtain renewable installation tokens without displaying them.
- Configure scoped GitHub CLI and Git authentication for the manager and Codex workers, without replacing your personal global login or embedding tokens in Git remote URLs.
- Configure bot commit attribution separately from push authentication.
- Update or restart existing workers where needed: changing credentials for new processes does not automatically update an already-running worker.
- Verify an API write and a temporary branch push under the bot identity, and read back their exact targets. Wiki authentication is checked separately rather than assumed to work.
- Keep CI monitoring and repair available under the App's own permissions. Failed CI returns a queued PR to worker execution; green current-head CI and agent review are required before requesting your approval.

If authentication or permissions fail, Hermes should report the blocker instead of silently publishing as you. The setup is complete only after both a manager action and a Codex-worker action are verified under the new identity.

You still approve PRs before merge. Sharing the bot identity does not give either agent permission to bypass that requirement.

## Later: mention-triggered tasks

No action is needed for mentions now. After identity/authentication works, webhook delivery, mention filtering and task routing can be configured as a separate step.

## References

- [Generate and manage an App private key](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/managing-private-keys-for-github-apps)
- [Generate an installation token and discover the installation ID](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app)
- [Choose App permissions](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/choosing-permissions-for-a-github-app)
- [CI-before-review procedure](Development-Process#ci-gate-for-the-human-review-queue)

hermes/gpt-6.1-sol-900k
