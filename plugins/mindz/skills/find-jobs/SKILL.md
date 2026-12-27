---
name: find-jobs
description: Find saved MINDZ jobs by title, Requisition ID or status, flag jobs needing attention or missing a linked shortlist, or check a saved job’s register row.
---

# Find jobs

Use the workspace UUID selected in this chat for the current account, or the one the recruiter explicitly requests, whenever a tool takes `tenant_id`. Follow the connector’s workspace discovery instructions only if the target is unresolved. A workspace-specific connection needs neither discovery nor a tenant argument.

For ordinary job searches, call `list_jobs` directly. Pass a title or Requisition ID as `q`, and `status: "active"` for open jobs. Keep the same filters when passing `nextCursor` as `after`; don’t present a partial page as the full result.

For jobs needing attention or questions about latest matches and linked shortlists, set `include_workflow: true`. Report `workflow.profileReadiness`. When there’s a latest match, `matchesCurrentProfile` compares its `jobProfileRevisionId` with the job’s current one: false means the run used another profile, null means unknown. It says nothing about changes to the candidate pool.

For “latest match complete but no shortlist linked”, keep jobs where `workflow.latestMatchRun.status` is `complete` and `workflow.latestShortlist` is explicitly null. Apply this across all pages. A link to an earlier run is a different case. No link doesn’t rule out historical versions or a pending paired shortlist.

When highlighting a job, give the reason and a useful next step from the returned state: [inspect its requirements](../prepare-job-profile/SKILL.md), [check a pending run](../manage-matches/SKILL.md) or [open a linked shortlist](../read-shortlist/SKILL.md). Respect known permissions. Don’t make extra calls or start work just to suggest a next step.

Show the Requisition ID, title when available, and status. If the recruiter wants an active job, use the returned status; a title match may also be closed. An access error is not an empty result or a reason to search another workspace.

If the recruiter asks to see a saved job’s live job register row, reuse that job’s `jobRegisterId` in the same workspace. If you don’t have it, read `get_job` with the exact Requisition ID. Pass the owning job register’s `jobRegisterId` as `job_register_id` and the same Requisition ID as `requisition_id` to `get_job_register_row`. There’s no need to list job registers or sync the job to inspect it. For a job not yet imported, [search the job register](../sync-job-register/SKILL.md).
