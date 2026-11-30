# MINDZ agent plugins

The `MINDZ` plugin lets recruiters find jobs and read their latest saved candidate shortlists. It uses the shared MINDZ connector; installing the plugin does not grant access to any workspace.

## Install in Claude Desktop

1. Open **Customize → Plugins → Add → Add marketplace**. Paste `https://github.com/MINDZ-AI-DEV/agent-plugins` and add the marketplace.
2. Select **MINDZ** and choose **Add**. On the plugin's **Connectors** tab, add the **MINDZ** connector if it shows **Not added**, then choose **Connect** and sign in with your own MINDZ-authorized account. If it already shows **Connected**, you're ready.
3. Open a chat and ask **“List active jobs in my MINDZ workspace.”** Pick a Requisition ID from the results and use it in your next request: **“Show the latest saved shortlist for `[Requisition ID]`.”** You can also type `/` and select **find-jobs** or **read-shortlist** from the `MINDZ` plugin.

You don't need a terminal, an API key, or a tenant-specific URL. With one authorized workspace, the assistant uses it automatically. With several, it asks you to choose. The plugin reads saved results; it doesn't run a match or generate a new shortlist.

For updates, use **Check for updates** on the marketplace or enable **Sync automatically**. See [Claude's plugin installation and update guide](https://claude.com/docs/plugins/overview).

## Validate locally

From the repository root, with the Claude CLI installed:

```sh
claude plugin validate --strict .
claude plugin validate --strict ./plugins/mindz
```
