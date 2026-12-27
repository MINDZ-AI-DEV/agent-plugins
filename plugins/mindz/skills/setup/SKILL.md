---
name: setup
description: Get started with MINDZ, identify the connected account, or check what the user can do in a workspace. Not a prerequisite for recruiting tasks.
---

# Set up MINDZ

Use the bundled MINDZ connection. If sign-in is needed, guide the user to **Connect** in their client. Never ask for credentials in chat.

- **Account only:** Call `get_current_user_identity({})` and report the connected email. Include the user ID if requested. Stop without looking up workspaces.
- **Setup or permissions:** Use `get_current_user` for both account and permissions. On a workspace-specific connection pass no arguments. On a shared connection pass the requested workspace UUID as `tenant_id`, or reuse this chat’s selection for this account if no switch was requested. Only if the target is unresolved, follow the connector’s `list_workspaces` instructions. Ask which workspace when the choice is ambiguous; never switch on an access error.
- **No workspace available:** Use `get_current_user_identity({})` to identify the connected account. Explain that no workspace was available for checking permissions, then stop.

If access could not be verified, follow the connector’s guidance and stop. Otherwise show the email, workspace (known name or slug, otherwise `workspace.tenantId`) and `workspace.role`. Explain the actions enabled by `workspace.permissions` in plain language, not by guessing from the role.

For onboarding, offer a couple of relevant starting points, such as [finding open jobs](../find-jobs/SKILL.md) with `readJobs`, [checking an import](../check-candidate-register/SKILL.md) with `readCandidateRegisterImports`, or [drafting a JD](../draft-job-description/SKILL.md) with `draftJobDescription`. Stop there. Don’t fetch recruiting data, test writes, or repeat setup before other tasks.
