# MINDZ recruiting plugin

Install **MINDZ** from the marketplace for the connector and its recruiting skills: [find jobs](plugins/mindz/skills/find-jobs/SKILL.md), [read a saved shortlist](plugins/mindz/skills/read-shortlist/SKILL.md), and [run matches and generate shortlists](plugins/mindz/skills/manage-matches/SKILL.md). Members have read-only access; recruiters and admins can run matches and generate shortlists in their MINDZ workspace. The plugin includes the server URL; you don’t need to add a separate connector.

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

## Sign out or switch MINDZ accounts

### ChatGPT

Open **Settings → Plugins → MINDZ → Connected accounts**. If **Connect another account** is available, select it and sign in with the other MINDZ email. Keep the first account connected. In chat, name the account you want to use: “Show open jobs using my work MINDZ account.” Switching workspaces does not switch accounts.

To remove just one account, open its **••• → Disconnect**. Other connections can stay active. If ChatGPT shows only **Connection**, use it to disconnect, then reconnect with the other email if needed. If disconnecting the last account removes the plugin, install it again before reconnecting. [OpenAI’s account guide](https://help.openai.com/en/articles/20001494-connecting-and-managing-app-accounts-in-chatgpt)

### Claude and local Codex

- **Claude:** Open **Customize → Connectors → MINDZ → Disconnect**. The plugin stays installed. To switch, select **Connect** and choose the other MINDZ email.
- **Local Codex:** Run `codex mcp logout MINDZ` on the computer where you installed the plugin. To switch, run `codex mcp login MINDZ`. Don’t use `codex logout`: that signs out of Codex itself.

If the browser preselects the previous identity, choose **Use another account**. To end the browser sign-in session, open [MINDZ logout](https://app.mindz.dev/logout) in the browser profile you used to sign in. This can also sign you out of other apps that share that sign-in session. To remove just one connected account, use **Disconnect** in your client instead.
