# MINDZ recruiting plugin

Find jobs, run matches and review shortlists in chat. Install **MINDZ** from the marketplace to get the recruiting skills and connector together.

[Install manually](#install-manually) · [Team setup](#install-for-a-team) · [Get started](#get-started) · [Schedule a briefing](#schedule-a-recruiting-briefing) · [Troubleshooting](#troubleshooting) · [Switch accounts](#sign-out-or-switch-mindz-accounts)

## Quick install

Paste this into Codex or Claude Code. If your client can’t install from chat, [choose your client below](#install-manually).

```text
Install the MINDZ plugin with its skills and connector from this marketplace:
https://github.com/MINDZ-AI-DEV/agent-plugins

Use the built-in marketplace. Reuse my existing installation and connection
if available. Guide me through sign-in if needed, then show my connected
MINDZ account, workspace and permissions.
```

## Install manually

**Marketplace URL:** `https://github.com/MINDZ-AI-DEV/agent-plugins`

<details>
<summary>Claude — desktop and web</summary>

1. Open [Claude Plugins](https://claude.ai/customize/plugins) or **Customize → Plugins** in Claude Desktop. Select **Add → Add marketplace** and paste the marketplace URL above.
2. Select **MINDZ → Add**. Install once for the same Claude account and organization; the plugin is available on both desktop and web.
3. Open the plugin’s **Connectors** tab. If MINDZ shows **Not added**, add it there. Select **Connect** and sign in with the email you use for MINDZ. If it shows **Connected**, you’re ready. [Claude’s plugin guide](https://claude.com/docs/plugins/overview#bundled-connectors)

For updates, turn on [Sync automatically](https://claude.com/docs/plugins/overview) for the GitHub marketplace you added.

</details>

<details>
<summary>Claude Code</summary>

Already added MINDZ on claude.ai? Start Claude Code with the same account and check `/plugin` for the [synced plugin](https://claude.com/docs/plugins/overview). Run `/reload-plugins` if prompted.

For a [Claude Code-only installation](https://code.claude.com/docs/en/plugins/install), run this in a Claude Code session:

```text
/plugin install mindz --marketplace MINDZ-AI-DEV/agent-plugins
```

If sign-in is needed, open [`/mcp`](https://code.claude.com/docs/en/mcp), select MINDZ and follow the browser prompt. Then run `/mindz:setup`. Installing from Claude Code doesn’t add the plugin to claude.ai.

For a marketplace added in Claude Code, open **`/plugin` → Marketplaces → mindz-agent-plugins** and enable [auto-update](https://code.claude.com/docs/en/plugins/install#turn-auto-update-on-or-off-for-a-marketplace). Run `/reload-plugins` to load an update in the current session.

</details>

<details>
<summary>OpenAI — desktop (Codex or ChatGPT Work)</summary>

Open **Plugins** and search for **MINDZ**. If it’s missing, select **Add marketplace** and paste the marketplace URL above. Select **MINDZ → Install** and connect your account. If the app doesn’t offer **Add marketplace**, use the Codex CLI instructions on the same computer, then restart the app.

</details>

<details>
<summary>Codex CLI</summary>

Already added the marketplace? Open [`/plugins`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#browse-plugins-with-plugins), select **mindz-agent-plugins** and install or enable **MINDZ**. Otherwise run these [commands](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-plugin) in your terminal:

```sh
codex plugin marketplace add MINDZ-AI-DEV/agent-plugins
codex plugin add mindz@mindz-agent-plugins
```

Start a new session and run [`/mcp`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#list-mcp-tools-with-mcp). If sign-in is needed, enter `/mcp login <name>` using the server name shown for MINDZ. Follow the browser prompt, then [check your access](#get-started) in the same session.

</details>

<details>
<summary>OpenAI — ChatGPT web</summary>

Open [ChatGPT Plugins](https://chatgpt.com/plugins) and look for **MINDZ** in your workspace directory or under **Personal** if shared with you. If available for web, select **Install** and connect your MINDZ account. If it’s missing, ask your admin about [team setup](#install-for-a-team).

Adding a local marketplace on desktop does not add it to the web directory. If you have a personal account and MINDZ isn’t listed, or the listing says [**Desktop only**](https://learn.chatgpt.com/docs/enterprise/plugin-management#desktop-only-plugins), use the desktop instructions for the full plugin.

For web access without the bundled skills, [add a custom MCP server](https://developers.openai.com/api/docs/guides/custom-mcp-server) at `https://app.mindz.dev/mcp` with **OAuth → Dynamic Client Registration**. Check [OpenAI’s current custom MCP availability and permissions](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) for what your account and workspace allow. Starting matches and generating shortlists also require write access in ChatGPT.

</details>

## Install for a team

<details>
<summary>Workspace and organization administrators</summary>

- **ChatGPT:** In **Admin → Plugins → Add → Import marketplace**, [import from GitHub](https://learn.chatgpt.com/docs/enterprise/plugin-management) using the marketplace URL above. Leave **Path** and **Branch** blank. For each eligible role, choose **Available** for self-installation or **Installed** to distribute MINDZ. Check access to the connector separately.
- **Claude:** In **Organization settings → Plugins & skills** (or **Plugins**), [set availability](https://claude.com/docs/plugins/admin) for MINDZ. If you manage a marketplace repository, use [Sync from GitHub](https://claude.com/docs/plugins/org-sync) with a repository your organization can connect. Otherwise, allow members to add the public marketplace using the Claude instructions above.

Each recruiter connects their own MINDZ account. Installing the plugin doesn’t grant workspace access or change their MINDZ role.

</details>

## Get started

Choose **Set up** if offered after installation, run `/mindz:setup` in Claude Code, or ask **“What can I do in my MINDZ workspace?”** Setup checks your account, workspace and permissions without starting any recruiting work. If you have several workspaces, name the one you want. You can keep using it in the same chat.

Try **“Show my open jobs and highlight which need attention.”** Then ask **“Preview matches for jobs 2 and 4 without starting them.”** The numbers refer to the list you saw. For one job, try **“Help me choose a job and review its saved shortlist.”**

Use plain language or pick a skill directly:

- **ChatGPT:** Type `@` and select MINDZ or a bundled skill.
- **Codex CLI:** Run `/skills` or type `$` to [choose a skill](https://learn.chatgpt.com/docs/build-skills), for example `$find-jobs`. Use desktop or CLI for the [full plugin](https://learn.chatgpt.com/docs/plugins); the IDE extension supports standalone skills only.
- **Claude Code:** Type `/mindz:` and choose a skill. You can [include your request after its name](https://code.claude.com/docs/en/skills#pass-arguments-to-skills), for example `/mindz:find-jobs Backend`.

### Keep a recruiting conversation

Use one chat per workspace or job. In [Codex CLI](https://learn.chatgpt.com/docs/developer-commands?surface=cli#rename-the-current-chat-with-rename) or [Claude Code](https://code.claude.com/docs/en/commands), use `/rename` to name it **REQ-123 — Backend Engineer** and `/resume` to return to it. In a new chat, name the workspace and job again if needed.

In Codex CLI, open [`/presets`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#reuse-prompts-and-commands-with-presets) and press **n** to save a frequent request, such as **“Show open MINDZ jobs that need attention.”** Open `/presets` and press its number to run it. Save the prompt, not a particular candidate’s details.

Use `/copy` in [Codex CLI](https://learn.chatgpt.com/docs/developer-commands?surface=cli#copy-the-latest-response-with-copy) or [Claude Code](https://code.claude.com/docs/en/commands) to select just a draft or follow-up prompt without copying the whole reply.

### Set preferences for a project

Use [ChatGPT project instructions](https://learn.chatgpt.com/docs/projects), [Codex project guidance](https://learn.chatgpt.com/docs/agent-configuration/agents-md) (`AGENTS.md`) or [Claude Code personal project preferences](https://code.claude.com/docs/en/memory) (`CLAUDE.local.md`). For example:

```text
Write recruiting updates in English. Lead with blockers and next steps.
When I request an export without naming a format, use Markdown.
```

Keep candidate details and credentials out of preferences. A preferred format isn’t a request to export, publish or share.

### Try a workflow

Replace the example IDs with your own. If you don’t know the Requisition ID, give the job title. If no saved job matches, you can ask to search the live job register without importing anything.

For a job description, paste your brief, attach it, or link a Google Doc your assistant can read. In [Codex](https://learn.chatgpt.com/docs/prompting) and [Claude Code](https://code.claude.com/docs/en/interactive-mode), type `@` to select a local file.

| Try asking | Claude Code example |
| --- | --- |
| Which MINDZ account am I using? | [`/mindz:setup Show my account only`](plugins/mindz/skills/setup/SKILL.md) |
| What’s on my plate today in MINDZ? | [`/mindz:find-jobs Which open jobs need attention?`](plugins/mindz/skills/find-jobs/SKILL.md) |
| Draft a job description from the attached hiring brief. | [`/mindz:draft-job-description Draft a JD from @hiring-brief.md`](plugins/mindz/skills/draft-job-description/SKILL.md) |
| Preview the register changes for REQ-123 without importing them. | [`/mindz:sync-job-register Preview REQ-123 only`](plugins/mindz/skills/sync-job-register/SKILL.md) |
| Is REQ-123 ready to match? Show its requirements. | [`/mindz:prepare-job-profile Check readiness and requirements for REQ-123`](plugins/mindz/skills/prepare-job-profile/SKILL.md) |
| Are our candidate imports up to date? | [`/mindz:check-candidate-register When was the last import? Any issues?`](plugins/mindz/skills/check-candidate-register/SKILL.md) |
| Has the latest match for REQ-123 finished? | [`/mindz:manage-matches Check the latest match for REQ-123`](plugins/mindz/skills/manage-matches/SKILL.md) |
| Draft a hiring-manager update for REQ-123. Don’t send it. | [`/mindz:find-jobs Draft a status update for the hiring manager for REQ-123`](plugins/mindz/skills/find-jobs/SKILL.md) |
| Preview matching REQ-123 and REQ-456 without starting either. | [`/mindz:match-selected-jobs Preview REQ-123 and REQ-456 only`](plugins/mindz/skills/match-selected-jobs/SKILL.md) |
| What evidence supports the top three rankings in the latest match? | [`/mindz:review-match-evidence Top 3 in the latest match for REQ-123`](plugins/mindz/skills/review-match-evidence/SKILL.md) |
| Why wasn’t this person shortlisted? | [`/mindz:explain-match-run-candidate Check this candidate against the selected shortlist`](plugins/mindz/skills/explain-match-run-candidate/SKILL.md) |
| What changed since the previous match for REQ-123? | [`/mindz:compare-saved-matches Last two completed matches for REQ-123`](plugins/mindz/skills/compare-saved-matches/SKILL.md) |
| Download the latest saved shortlist for REQ-123 as CSV. | [`/mindz:read-shortlist Download the latest saved shortlist for REQ-123 as CSV`](plugins/mindz/skills/read-shortlist/SKILL.md) |

For these follow-ups, choose the skill explicitly if your assistant needs a hint. Candidate numbers refer to the list you just reviewed.

| Try asking | Codex CLI | Claude Code |
| --- | --- | --- |
| Can I create a Google Sheet from a saved shortlist in this chat? Don’t create one. | `$setup` | `/mindz:setup` |
| Apply suggestions 1 and 3 to the JD. Show me what changed and leave the rest as is. | `$draft-job-description` | `/mindz:draft-job-description` |
| Which Backend jobs in the live job register haven’t been imported? Don’t sync anything. | `$sync-job-register` | `/mindz:sync-job-register` |
| List saved reports for REQ-123 and flag any based on an older match. | `$read-shortlist` | `/mindz:read-shortlist` |
| Compare candidates 2 and 5 against the requirements for this job. | `$review-match-evidence` | `/mindz:review-match-evidence` |
| Draft interview questions to clarify gaps in candidate 3’s evidence. | `$explain-match-run-candidate` | `/mindz:explain-match-run-candidate` |
| Which open jobs should I consider rematching? Don’t start any runs. | `$find-jobs` | `/mindz:find-jobs` |
| Draft a weekly recruiting update with completed matches, linked shortlists and blockers. Omit candidate details. | `$find-jobs` | `/mindz:find-jobs` |

The weekly update highlights the latest result for each job, not every event. Ask for the full history for specific jobs if you need totals. A later candidate import alone doesn’t mean the candidate pool changed.

When you want to make a change, specify the scope. For example:

- “Sync only REQ-123” imports one row. “Sync the whole job register” imports all rows.
- “Analyze the job description for REQ-123 without matching” prepares the profile. A new match can also do this when needed.
- “Run a new match for REQ-123 and generate a shortlist” starts both. “Generate a shortlist from this completed match” reuses the saved run.

### Set up registers

Ask **“List our job and candidate registers with links.”** Use the links for inspection. To configure a register as a workspace admin or owner, provide the original Google Drive or Sheets link and specify the worksheet selection.

- [Candidate register](plugins/mindz/skills/check-candidate-register/SKILL.md#configure-a-register): “Create a candidate register named Hiring from the Applicants tab in this workbook.” Saving doesn’t check access or import candidates. Admins and owners can [preview or sync the full register](plugins/mindz/skills/check-candidate-register/SKILL.md#preview-or-sync-a-register). Recruiters can also search, inspect and sync a single row. Try “Find Ada in Hiring and show me the live row without importing it.”
- [Job register](plugins/mindz/skills/sync-job-register/SKILL.md#preview-or-configure-a-register): “Preview a new register called Hiring using the Openings tab. Map Requisition ID to Req ID, title to Role, job description URL to JD Link and status to Status. Don’t save yet.” Ask to save the setup when ready. Sync jobs separately.

For either register, leaving the worksheet unspecified and omitting `gid` selects **all tabs**. Preview the selection first, especially if the workbook has archived tabs. To change an existing register, give its ID. Several registers can share a name or file. Changes affect future imports, not saved records. [Choosing your Drive account](plugins/mindz/skills/sync-job-register/SKILL.md#choose-a-personal-drive-account) affects only your own reads, not other workspace members.

### Resume pending work

In the same chat, ask **“Has that finished?”** In a new chat, paste the status request from your receipt. It identifies the workspace, job and original operation so you can check it even after a newer run starts. For a separately requested shortlist, keep both the match run and shortlist IDs.

For a one-time watch, ask in the chat with the receipt:

> Check this match and its paired shortlist every five minutes for up to 30 minutes. Tell me when the shortlist is saved or if progress stops. Don’t rerun anything.

Use an [in-chat scheduled task](https://learn.chatgpt.com/docs/automations#schedule-a-task-inside-a-chat) where available or [session scheduling in Claude Code](https://code.claude.com/docs/en/scheduled-tasks). Keep the Claude Code session open. Ask to cancel the check to stop early. If the client can’t monitor the run, use the receipt for a manual check.

### Schedule a recruiting briefing

Try this once in your chosen workspace. Replace `[workspace]` with the workspace name or ID.

> Give me a read-only MINDZ briefing for [workspace]. Highlight open jobs where the latest match used a different job profile or finished successfully but no shortlist is linked. Summarize the latest candidate import status and row counts. Omit candidate details and don’t start any work.

In the same chat, ask **“What changed since my last briefing?”** MINDZ compares complete job lists for the same account, workspace and filters. Without a comparable earlier list, you’ll get the current view instead.

To repeat it, use [ChatGPT or Codex scheduled tasks](https://learn.chatgpt.com/docs/automations) or [Claude Code Desktop scheduled tasks](https://code.claude.com/docs/en/desktop-scheduled-tasks). Set the frequency, time and time zone, and make sure the task can access MINDZ. Use the same prompt with the explicit workspace; a fresh session won’t inherit your selection. If scheduling or connector access isn’t available, run the prompt in chat instead.

## Export or publish a saved shortlist

If you say **“Send me the report”**, specify where you want it: in chat, as a local download, or in your connected Google account. For example, **“Download this shortlist as Markdown”** or **“Create a Google Sheet in My Drive from this shortlist.”**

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

<details>
<summary>Check installation, sign-in, permissions or missing tools</summary>

First check which plugin is installed and enabled: **Plugins** on desktop, `/plugins` in Codex CLI or `/plugin` in Claude Code. For the installed version, run `codex plugin list --marketplace mindz-agent-plugins --json` or `claude plugin list` in your terminal. Then ask **“Which MINDZ account am I using?”** to verify the connection.

For a specific task, ask what this chat can do. MINDZ permissions, the tools your assistant can use here and access to a Google destination are separate. A capability check doesn’t create a test file or prove folder access.

| Symptom | What to do |
| --- | --- |
| Skills appear but MINDZ can’t connect | In [Claude Code](https://code.claude.com/docs/en/mcp#authenticate-with-remote-mcp-servers), open `/mcp` and select MINDZ to sign in or reconnect. In [Codex CLI](https://learn.chatgpt.com/docs/developer-commands?surface=cli#list-mcp-tools-with-mcp), check `/mcp verbose` and use `/mcp login <name>` with the listed server name. On desktop, open the connector settings. Don’t add a second server. |
| Wrong jobs or missing access | Ask “Which MINDZ account and workspace am I using?” Name the intended workspace, or [switch accounts](#sign-out-or-switch-mindz-accounts) if the email is wrong. |
| I can view jobs but can’t run matches | Ask “Can I run matches in this workspace?” If the permission is missing, contact the workspace admin. Reinstalling won’t change your role. |
| New skills are missing | Update the plugin from its marketplace and start a new session. In Claude Code, check [`/plugin`](https://code.claude.com/docs/en/plugins/install) and run `/reload-plugins` after updating. In Codex, refresh the catalog with `codex plugin marketplace upgrade mindz-agent-plugins`, then check **Plugins** for an update. |
| A new MINDZ tool is missing from an existing skill | Check the tools in `/mcp` or the connector settings. In [Claude Code](https://code.claude.com/docs/en/mcp#server-status-detail), select MINDZ and reconnect. Elsewhere, refresh the tools if offered, then start a new chat. Updating the plugin alone doesn’t refresh the server’s tool list. |

</details>

## Sign out or switch MINDZ accounts

### ChatGPT

Open **Settings → Plugins → MINDZ → Connected accounts**. If **Connect another account** is available, select it and sign in with the other MINDZ email. Keep the first account connected. In chat, name the account you want to use: “Show open jobs using my work MINDZ account.” Switching workspaces does not switch accounts.

To remove just one account, open its **••• → Disconnect**. Other connections can stay active. If ChatGPT shows only **Connection**, use it to disconnect, then reconnect with the other email if needed. If disconnecting the last account removes the plugin, install it again before reconnecting. [OpenAI’s account guide](https://help.openai.com/en/articles/20001494-connecting-and-managing-app-accounts-in-chatgpt)

### Claude and local Codex

- **Claude:** Open **Customize → Connectors → MINDZ → Disconnect**. The plugin stays installed. To switch, select **Connect** and choose the other MINDZ email.
- **Local Codex:** Run `codex mcp logout MINDZ` on the computer where you installed the plugin. To switch, run `codex mcp login MINDZ`. Don’t use `codex logout`: that signs out of Codex itself.

If the browser preselects the previous identity, choose **Use another account**. To end the browser sign-in session, open [MINDZ logout](https://app.mindz.dev/logout) in the browser profile you used to sign in. This can also sign you out of other apps that share that sign-in session. To remove just one connected account, use **Disconnect** in your client instead.
