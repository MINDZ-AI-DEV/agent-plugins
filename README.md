# MINDZ recruiting plugin

Install **MINDZ** from the marketplace for the connector and its recruiting skills. The server URL is included; you don’t need a separate connector.

Already installed? [Check your access and try a workflow](#get-started) · [Troubleshooting](#troubleshooting) · [Switch accounts](#sign-out-or-switch-mindz-accounts)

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

## Install manually

**Marketplace URL:** `https://github.com/MINDZ-AI-DEV/agent-plugins`

### Claude — desktop and web

1. In Claude Desktop or on [claude.ai](https://claude.ai), open **Customize → Plugins → Add → Add marketplace**. Paste the marketplace URL above.
2. Select **MINDZ → Add**. Install once for the same Claude account and organization; the plugin is available on both desktop and web.
3. Open the plugin’s **Connectors** tab. If MINDZ shows **Not added**, add it there. Select **Connect** and sign in with the email you use for MINDZ. If it shows **Connected**, you’re ready. [Claude’s plugin guide](https://claude.com/docs/plugins/overview#bundled-connectors)

### Claude Code

Already added MINDZ on claude.ai? Start Claude Code with the same account and check `/plugin` for the [synced plugin](https://claude.com/docs/plugins/overview). Run `/reload-plugins` if prompted.

For a [Claude Code-only installation](https://code.claude.com/docs/en/plugins/install), run this in a Claude Code session:

```text
/plugin install mindz --marketplace MINDZ-AI-DEV/agent-plugins
```

If sign-in is needed, open [`/mcp`](https://code.claude.com/docs/en/mcp), select MINDZ and follow the browser prompt. Then run `/mindz:setup`. Installing from Claude Code doesn’t add the plugin to claude.ai.

### OpenAI — desktop (Codex or ChatGPT Work)

Open **Plugins**, add the marketplace URL above, then select **MINDZ → Install** and connect your account. If the app doesn’t offer **Add marketplace**, use the CLI below on the same computer, then restart the app.

Already added the marketplace? Paste this [Codex install link](https://learn.chatgpt.com/docs/reference/commands#plugin-install) into your browser’s address bar:

```text
codex://plugins/install/mindz?marketplace=mindz-agent-plugins
```

### Codex CLI

Run these [plugin commands](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-plugin) in your terminal. Skip the first if the marketplace is already registered.

```sh
codex plugin marketplace add MINDZ-AI-DEV/agent-plugins
codex plugin add mindz@mindz-agent-plugins
```

Start a new session and [check your access](#get-started). If prompted, sign in with your MINDZ account.

### OpenAI — ChatGPT web

1. On [chatgpt.com](https://chatgpt.com), open **Plugins** and look for **MINDZ** in your workspace directory or under **Personal** if it was shared with you. If available for web, select **Install** and connect your own MINDZ account.
2. **If MINDZ isn’t available in your workspace:** Ask a workspace admin to check **Admin Console → Plugins**. If the marketplace is missing, [import it from GitHub](https://help.openai.com/en/articles/20001504-importing-and-syncing-plugin-marketplaces-from-github) via **Add → Import marketplace**; use the marketplace URL as **Source** and leave **Path** and **Branch** blank. For each workspace role that needs MINDZ, set the plugin’s **Installation policy** to **Available** (members install it) or **Installed** (installed for them). Each recruiter still connects their own MINDZ account.

Adding a local marketplace on desktop does not add it to the web directory. If you have a personal account and MINDZ isn’t listed, or the listing says [**Desktop only**](https://learn.chatgpt.com/docs/enterprise/plugin-management#desktop-only-plugins), use the desktop instructions for the full plugin.

For web access without the bundled skills, [add a custom MCP server](https://developers.openai.com/api/docs/guides/custom-mcp-server) at `https://app.mindz.dev/mcp` with **OAuth → Dynamic Client Registration**. Check [OpenAI’s current custom MCP availability and permissions](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) for what your account and workspace allow. Starting matches and generating shortlists also require write access in ChatGPT.

## Get started

Choose **Set up** if offered after installation, run `/mindz:setup` in Claude Code, or ask **“What can I do in my MINDZ workspace?”** Setup checks your account, workspace and permissions without starting any recruiting work. If you have several workspaces, name the one you want. You can keep using it in the same chat.

Try **“Show my open jobs and highlight which need attention.”** Then pick a job and ask **“Is its latest match based on the current job profile?”** or **“Show its latest saved shortlist.”** You don’t need to repeat the job ID when the selection is clear.

Use plain language in any client with the plugin. In Claude Code you can also invoke a [skill by name](https://code.claude.com/docs/en/skills). Replace the example IDs with your own.

| Try asking | Claude Code skill |
| --- | --- |
| Which MINDZ account am I using? | [`/mindz:setup`](plugins/mindz/skills/setup/SKILL.md) |
| Show open jobs where the latest match is complete but no shortlist is linked. | [`/mindz:find-jobs`](plugins/mindz/skills/find-jobs/SKILL.md) |
| Draft a job description from this hiring brief for my review. | [`/mindz:draft-job-description`](plugins/mindz/skills/draft-job-description/SKILL.md) |
| Preview the register changes for REQ-123 without importing them. | [`/mindz:sync-job-register`](plugins/mindz/skills/sync-job-register/SKILL.md) |
| Is REQ-123 ready to match? Show its requirements. | [`/mindz:prepare-job-profile`](plugins/mindz/skills/prepare-job-profile/SKILL.md) |
| Which rows need review in the latest candidate import? | [`/mindz:check-candidate-register`](plugins/mindz/skills/check-candidate-register/SKILL.md) |
| Has the latest match for REQ-123 finished? | [`/mindz:manage-matches`](plugins/mindz/skills/manage-matches/SKILL.md) |
| Preview matching REQ-123 and REQ-456 without starting either. | [`/mindz:match-selected-jobs`](plugins/mindz/skills/match-selected-jobs/SKILL.md) |
| What evidence supports the top three rankings for this match? | [`/mindz:review-match-evidence`](plugins/mindz/skills/review-match-evidence/SKILL.md) |
| Explain this candidate’s rank and check whether they made this shortlist. | [`/mindz:explain-match-run-candidate`](plugins/mindz/skills/explain-match-run-candidate/SKILL.md) |
| Compare the last two completed matches for REQ-123. | [`/mindz:compare-saved-matches`](plugins/mindz/skills/compare-saved-matches/SKILL.md) |
| Download the latest saved shortlist for REQ-123 as CSV. | [`/mindz:read-shortlist`](plugins/mindz/skills/read-shortlist/SKILL.md) |

When you want to make a change, specify the scope. For example:

- “Sync only REQ-123” imports one row. “Sync the whole job register” imports all rows.
- “Analyze the job description for REQ-123 without matching” prepares the profile. A new match can also do this when needed.
- “Run a new match for REQ-123 and generate a shortlist” starts both. “Generate a shortlist from this completed match” reuses the saved run.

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

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| Skills appear but MINDZ can’t connect | Open the plugin’s connector settings and sign in. In Claude Code use `/mcp`; in local Codex use `codex mcp login MINDZ`. Don’t add a second server. |
| Wrong jobs or missing access | Ask “Which MINDZ account and workspace am I using?” Name the intended workspace, or [switch accounts](#sign-out-or-switch-mindz-accounts) if the email is wrong. |
| I can view jobs but can’t run matches | Ask “Can I run matches in this workspace?” If the permission is missing, contact the workspace admin. Reinstalling won’t change your role. |
| New skills are missing | Update the plugin from its marketplace and start a new session. In Claude Code, check [`/plugin`](https://code.claude.com/docs/en/plugins/install) and run `/reload-plugins` after updating. In Codex, refresh the catalog with `codex plugin marketplace upgrade mindz-agent-plugins`, then check **Plugins** for an update. |
| A new MINDZ tool is missing from an existing skill | Refresh the connector’s tools if your client offers that option, then start a new chat. Updating the plugin alone doesn’t refresh the server’s tool list. |

## Sign out or switch MINDZ accounts

### ChatGPT

Open **Settings → Plugins → MINDZ → Connected accounts**. If **Connect another account** is available, select it and sign in with the other MINDZ email. Keep the first account connected. In chat, name the account you want to use: “Show open jobs using my work MINDZ account.” Switching workspaces does not switch accounts.

To remove just one account, open its **••• → Disconnect**. Other connections can stay active. If ChatGPT shows only **Connection**, use it to disconnect, then reconnect with the other email if needed. If disconnecting the last account removes the plugin, install it again before reconnecting. [OpenAI’s account guide](https://help.openai.com/en/articles/20001494-connecting-and-managing-app-accounts-in-chatgpt)

### Claude and local Codex

- **Claude:** Open **Customize → Connectors → MINDZ → Disconnect**. The plugin stays installed. To switch, select **Connect** and choose the other MINDZ email.
- **Local Codex:** Run `codex mcp logout MINDZ` on the computer where you installed the plugin. To switch, run `codex mcp login MINDZ`. Don’t use `codex logout`: that signs out of Codex itself.

If the browser preselects the previous identity, choose **Use another account**. To end the browser sign-in session, open [MINDZ logout](https://app.mindz.dev/logout) in the browser profile you used to sign in. This can also sign you out of other apps that share that sign-in session. To remove just one connected account, use **Disconnect** in your client instead.
