---
name: setup
description: Set up MINDZ, identify the connected account, or check whether this workspace and chat support a task such as exporting to Google Sheets. Not a prerequisite for recruiting tasks.
---

# Set up MINDZ

Use the bundled MINDZ connection. If sign-in is needed, guide the user to **Connect** in their client. Never ask for credentials in chat.

- **Account only:** Call `get_current_user_identity({})` and report the connected email. Include the user ID if requested. Stop without looking up workspaces.
- **Setup or permissions:** Use `get_current_user` for both account and permissions. On a workspace-specific connection pass no arguments. On a shared connection pass the requested workspace UUID as `tenant_id`, or reuse this chat’s selection for this account if no switch was requested. Only if the target is unresolved, follow the connector’s `list_workspaces` instructions. Ask which workspace when the choice is ambiguous; never switch on an access error.
- **No workspace available:** Use `get_current_user_identity({})` to identify the connected account. Explain that no workspace was available for checking permissions, then stop.

If access could not be verified, follow the connector’s guidance and stop. Otherwise show the email, workspace (known name or slug, otherwise `workspace.tenantId`) and `workspace.role`. Explain the actions enabled by `workspace.permissions` in plain language, not by guessing from the role.

For onboarding, offer a couple of relevant starting prompts, each in its own fenced text block, such as [finding open jobs](../find-jobs/SKILL.md) with `readJobs`, [checking an import](../check-candidate-register/SKILL.md) with `readCandidateRegisterImports`, or [drafting a JD](../draft-job-description/SKILL.md) with `draftJobDescription`. Don’t fetch recruiting data, test writes, or repeat setup before other tasks.

## Can I do this here?

Only for a capability question, distinguish the workspace grant, tools available in this chat and any unverified destination access. Use the client’s tool search if available before reporting a missing tool. If discovery is unavailable, say what you can’t verify. Don’t perform the task to test it.

For example, [creating a Google Sheet from a saved shortlist](../read-shortlist/SKILL.md#publish-to-google-sheets) needs `readJobs`, `get_shortlist_export` and Google tools to create, write and verify a spreadsheet. Drive upload alone isn’t enough. A listed tool doesn’t prove the Google account can write to a particular folder. If only Sheets is missing, offer a CSV download instead.
