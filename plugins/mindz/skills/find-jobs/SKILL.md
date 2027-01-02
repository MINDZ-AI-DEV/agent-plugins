---
name: find-jobs
description: Find MINDZ jobs by title, Requisition ID or status, inspect register rows, review which jobs to rematch, compare briefings or draft weekly recruiting and hiring-manager updates.
---

# Find jobs

Use the workspace UUID selected in this chat for the current account, or the one the recruiter explicitly requests, whenever a tool takes `tenant_id`. Follow the connector’s workspace discovery instructions only if the target is unresolved. A workspace-specific connection needs neither discovery nor a tenant argument.

For a job list, call `list_jobs` directly. Pass `status: "active"` for open jobs and `q` for a title or Requisition ID. Number the results and show each Requisition ID, title when available and status. Keep the same filters when passing `nextCursor` as `after`; don’t present a partial page as the full result. An access error is not an empty result or a reason to search another workspace.

If a completed title or ID search finds nothing, name any filters and offer to [search the live job register](../sync-job-register/SKILL.md) with the same query unless `readJobRegisterRows` is known to be unavailable. Don’t assume the job is missing from the register or sync it.

## Choose a saved job

For a job-specific task, honor the requested Requisition ID, title or partial ID. Reuse matching results or search as needed, including closed jobs unless asked to filter. Page as needed to disambiguate. If no target was given, reuse the clear selection in this chat and workspace.

If there’s still no target, offer a few open jobs and an option to search by title or ID. For an ambiguous search, offer the matching jobs instead. Use the client’s choice UI if available, otherwise a short numbered list. Let the recruiter choose; never assume the first result. Keep the selected job for follow-ups.

For numbered choices like “jobs 2 and 4”, use the list shown in this chat for this account and workspace. Reuse those exact Requisition IDs, never the positions in a fresh search. If the list or any number is unclear, clarify the selection first. Selection alone doesn’t authorize a submission.

## Jobs needing attention

For briefings, jobs needing attention, rematch reviews or questions about latest matches and linked shortlists, set `include_workflow: true`. Report `workflow.profileReadiness`. When there’s a latest match, `matchesCurrentProfile` compares its `jobProfileRevisionId` with the job’s current one: false means the run used another profile, null means unknown. It says nothing about changes to the candidate pool.

For “which jobs should I rematch?”, flag open jobs with a ready profile and a completed latest run where `matchesCurrentProfile` is false. Separate jobs with no saved run, blocked profiles and pending or unsuccessful runs. If permitted, [summarize the latest candidate imports](../check-candidate-register/SKILL.md) once for the workspace. Separately note successful imports that finished after a completed match’s `completedAt`: timing doesn’t prove the pool changed or that a job needs rerunning. Don’t start work.

For “latest match complete but no shortlist linked”, keep jobs where `workflow.latestMatchRun.status` is `complete` and `workflow.latestShortlist` is explicitly null. Apply this across all pages. A link to an earlier run is a different case. No link doesn’t rule out historical versions or a pending paired shortlist.

For a job overview, lead with **Requisition ID — title** when known. Show profile readiness, latest match status, whether it used the current profile, and the linked shortlist. Use one row per job for several jobs. Label a link to a different run as such. Keep run and shortlist IDs in the receipt, not the headline.

Explain what needs attention and offer a relevant next step: [inspect requirements](../prepare-job-profile/SKILL.md), [check a pending run](../manage-matches/SKILL.md) or [open a linked shortlist](../read-shortlist/SKILL.md). Respect known permissions. Put a suggested prompt in its own fenced text block. Don’t make extra calls just to fill a table or suggest a next step.

## Briefings and hiring-manager updates

For a recruiting briefing, group open jobs by what needs attention. This is workspace activity, not a list of jobs personally assigned to the recruiter. If requested, add [candidate import summaries](../check-candidate-register/SKILL.md) without fetching individual rows. Mark unavailable sections as such. Keep the briefing read-only and omit candidate details.

For “what changed since my last briefing?”, compare a fresh, complete list with the previous complete briefing in this chat for the same account, workspace and filters. Match by `jobId`. Highlight changes in readiness, latest run or status, and linked shortlist. Say “new to this list” or “no longer listed”, not “created” or “closed”. If either snapshot is incomplete or unavailable, give the current view with its limits instead of inferring changes.

Only schedule on explicit request. Use the client’s native scheduler with the chosen workspace, cadence, time and time zone. Give it a one-off read-only prompt, not the scheduling request. If scheduling is unavailable, offer the prompt to run manually. A scheduled run must stop and report if it can’t identify or access the requested workspace.

For a weekly recruiting update, state the date range, time zone and job scope. Summarize progress and blockers. Highlight the latest run if `status` is `complete` and `completedAt` falls in the period. Check the linked shortlist’s `generatedAt` independently. Label this a snapshot, not activity totals. For all activity, follow the [job-wide history procedure](../read-shortlist/SKILL.md) for the requested jobs. Older runs can finish or receive a shortlist this week. Flag incomplete coverage and omit candidate details.

For a hiring-manager update, draft a short message for the selected job. Use its saved workflow from the job overview or `get_job` to summarize progress, any blocker and the next step. Distinguish an earlier shortlist from the latest run. Omit candidate details by default.

Put each draft alone in a fenced text block in chat, with receipts and suggested prompts outside it. Don’t start work, publish or send the draft.

## Live job register

For “which jobs haven’t been imported?”, [compare the live register with saved jobs](../sync-job-register/SKILL.md#find-unimported-jobs). A saved job search alone can’t answer that.

If the recruiter asks to see a saved job’s live job register row, reuse that job’s `jobRegisterId` in the same workspace. If you don’t have it, read `get_job` with the exact Requisition ID. Pass the owning job register’s `jobRegisterId` as `job_register_id` and the same Requisition ID as `requisition_id` to `get_job_register_row`. There’s no need to list job registers or sync the job to inspect it.
