# MINDZ recruiting plugin

Install **MINDZ** from the marketplace for the connector and its recruiting skills. The server URL is included; you don’t need a separate connector.

| What you want to do | Skill |
| --- | --- |
| Find open jobs or see which need attention | [Find jobs](plugins/mindz/skills/find-jobs/SKILL.md) |
| Turn a hiring brief into a JD for review | [Draft a job description](plugins/mindz/skills/draft-job-description/SKILL.md) |
| Find a row in a job register, or import its changes or the whole job register | [Sync job register rows](plugins/mindz/skills/sync-job-register/SKILL.md) |
| Inspect requirements or analyze a JD without matching | [Prepare a job profile](plugins/mindz/skills/prepare-job-profile/SKILL.md) |
| Check a candidate register import or locate rows with issues | [Check a candidate register](plugins/mindz/skills/check-candidate-register/SKILL.md) |
| Run a match, generate a shortlist, or track either | [Manage matches](plugins/mindz/skills/manage-matches/SKILL.md) |
| Preview or run matches for several selected jobs | [Match selected jobs](plugins/mindz/skills/match-selected-jobs/SKILL.md) |
| See the evidence behind a saved ranking | [Review match evidence](plugins/mindz/skills/review-match-evidence/SKILL.md) |
| Check one candidate’s saved rank, evidence, and shortlist inclusion | [Explain a candidate’s ranking in a match run](plugins/mindz/skills/explain-match-run-candidate/SKILL.md) |
| See what changed between two saved job matches | [Compare saved matches](plugins/mindz/skills/compare-saved-matches/SKILL.md) |
| Read, download, or publish a saved shortlist | [Read a shortlist](plugins/mindz/skills/read-shortlist/SKILL.md) |

Workspace permissions determine which operations are available.

## Quick install

Copy and paste this prompt into Codex or Claude Code. If your app can’t install plugins from chat, follow the manual instructions below.

```text
Install the MINDZ plugin from the official marketplace:

https://github.com/MINDZ-AI-DEV/agent-plugins

Use the native plugin marketplace functionality.
Ensure the bundled skills and MCP connector are installed.
Reuse an existing installation and authorization if available.
Guide me through sign-in if necessary.

Verify the connection and tell me which MINDZ account
is connected and what permissions I have.
```

**Marketplace URL:** `https://github.com/MINDZ-AI-DEV/agent-plugins`

## Claude — desktop and web

1. In Claude Desktop or on [claude.ai](https://claude.ai), open **Customize → Plugins → Add → Add marketplace**. Paste the marketplace URL above.
2. Select **MINDZ → Add**. Install once for the same Claude account and organization; the plugin is available on both desktop and web.
3. Open the plugin’s **Connectors** tab. If MINDZ shows **Not added**, add it there. Select **Connect** and sign in with the email you use for MINDZ. If it shows **Connected**, you’re ready. [Claude’s plugin guide](https://claude.com/docs/plugins/overview#bundled-connectors)

## OpenAI — desktop (Codex or ChatGPT Work)

1. Open **Plugins** in Codex and add the marketplace URL above. If your desktop app has no option to add a marketplace, register it on the same computer with the [Codex CLI](https://developers.openai.com/plugins/build/plugins#add-a-marketplace-from-the-cli), then restart the desktop app:

   ```sh
   codex plugin marketplace add MINDZ-AI-DEV/agent-plugins
   ```

2. In **Plugins**, choose the MINDZ marketplace, select **MINDZ → Install**, and connect your MINDZ account when prompted. Start a new chat and ask **“What open jobs are in my workspace?”**

## OpenAI — ChatGPT web

1. On [chatgpt.com](https://chatgpt.com), open **Plugins** and look for **MINDZ** in your workspace directory or under **Personal** if it was shared with you. If available for web, select **Install** and connect your own MINDZ account.
2. **If MINDZ isn’t available in your workspace:** Ask a workspace admin to check **Admin Console → Plugins**. If the marketplace is missing, [import it from GitHub](https://help.openai.com/en/articles/20001504-importing-and-syncing-plugin-marketplaces-from-github) via **Add → Import marketplace**; use the marketplace URL as **Source** and leave **Path** and **Branch** blank. For each workspace role that needs MINDZ, set the plugin’s **Installation policy** to **Available** (members install it) or **Installed** (installed for them). Each recruiter still connects their own MINDZ account.

Adding a local marketplace on desktop does not add it to the web directory. If you have a personal account and MINDZ isn’t listed, or the listing says [**Desktop only**](https://learn.chatgpt.com/docs/enterprise/plugin-management#desktop-only-plugins), use the desktop instructions for the full plugin.

For web access without the bundled skills, [add a custom MCP server](https://developers.openai.com/api/docs/guides/custom-mcp-server) at `https://app.mindz.dev/mcp` with **OAuth → Dynamic Client Registration**. Check [OpenAI’s current custom MCP availability and permissions](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) for what your account and workspace allow. Starting matches and generating shortlists also require write access in ChatGPT.

## Export or publish a saved shortlist

MINDZ exports the same saved shortlist in two formats: **CSV** (`.csv`, the default) for working with rows and columns, and **Markdown** (`.md`) for reading the shortlist with headings, a candidate table, and source links. Neither export reruns the match or generates a new shortlist.

| What you want | CSV | Markdown |
| --- | --- | --- |
| Read it in chat | “Show the saved shortlist as CSV text.” | “Show the saved shortlist as Markdown.” |
| Save it locally | “Download the shortlist as a CSV file.” | “Download the shortlist as a Markdown file.” |
| Upload the original to Drive | “Save the CSV in My Drive.” It stays a `.csv`, not a spreadsheet. | “Save the Markdown in My Drive.” It stays a `.md` file that [Google Docs can edit in place](https://support.google.com/docs/answer/18289341?hl=en). |
| Create a native Google file | “Create a Google Sheet from the shortlist.” Ranks and scores are numbers; IDs and notes stay text. To replace a shortlist in an existing Sheet, specify the tab and range to replace. | “Convert the shortlist to a native Google Doc.” This creates a Docs file rather than uploading the `.md` file. |

Ask for both the original and the native Google file if you want both. For a custom Doc or Sheet, you can also name the saved fields you need, such as rank, score, and source links. If you’ve edited the shortlist, provide that file or its Drive link so the plugin uses your reviewed copy instead of exporting the generated version again.

Local downloads don’t require Google. If your client can’t save the file directly, ask for a download link and open it while signed in to MINDZ.

For Google uploads, connect a Google Drive account with write access and name the destination (My Drive or a specific folder). In Claude, enable the [Google Docs or Google Sheets connector](https://support.claude.com/en/articles/10166901-use-google-workspace-connectors) for native editing; these are separate from the Drive connector used for uploads.

## Sign out or switch MINDZ accounts

### ChatGPT

Open **Settings → Plugins → MINDZ → Connected accounts**. If **Connect another account** is available, select it and sign in with the other MINDZ email. Keep the first account connected. In chat, name the account you want to use: “Show open jobs using my work MINDZ account.” Switching workspaces does not switch accounts.

To remove just one account, open its **••• → Disconnect**. Other connections can stay active. If ChatGPT shows only **Connection**, use it to disconnect, then reconnect with the other email if needed. If disconnecting the last account removes the plugin, install it again before reconnecting. [OpenAI’s account guide](https://help.openai.com/en/articles/20001494-connecting-and-managing-app-accounts-in-chatgpt)

### Claude and local Codex

- **Claude:** Open **Customize → Connectors → MINDZ → Disconnect**. The plugin stays installed. To switch, select **Connect** and choose the other MINDZ email.
- **Local Codex:** Run `codex mcp logout MINDZ` on the computer where you installed the plugin. To switch, run `codex mcp login MINDZ`. Don’t use `codex logout`: that signs out of Codex itself.

If the browser preselects the previous identity, choose **Use another account**. To end the browser sign-in session, open [MINDZ logout](https://app.mindz.dev/logout) in the browser profile you used to sign in. This can also sign you out of other apps that share that sign-in session. To remove just one connected account, use **Disconnect** in your client instead.
