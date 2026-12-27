---
name: find-jobs
description: Find saved MINDZ jobs by title or Requisition ID, or check a saved job’s job register row.
---

# Find jobs

Use the workspace UUID selected in this chat for the current account, or the one the recruiter explicitly requests, whenever a tool takes `tenant_id`. Follow the connector’s workspace discovery instructions only if the target is unresolved. A workspace-specific connection needs neither discovery nor a tenant argument.

For ordinary job searches, call `list_jobs` directly. Pass a title or Requisition ID as `q`, and `status: "active"` for open jobs. Keep the same filters when passing `nextCursor` as `after`; don’t present a partial page as the full result.

For jobs needing attention, set `include_workflow: true` for readiness, latest match and saved shortlist. The job’s `jobProfileRevisionId` is current; `workflow.latestMatchRun.jobProfileRevisionId` is the revision used by that run. Use `matchesCurrentProfile` for the comparison: null means unknown. It says nothing about changes to the candidate pool.

Show the Requisition ID, title when available, and status. If the recruiter wants an active job, use the returned status; a title match may also be closed. An access error is not an empty result or a reason to search another workspace.

If the recruiter asks to see a saved job’s live job register row, reuse that job’s `jobRegisterId` in the same workspace. If you don’t have it, read `get_job` with the exact Requisition ID. Pass the owning job register’s `jobRegisterId` as `job_register_id` and the same Requisition ID as `requisition_id` to `get_job_register_row`. There’s no need to list job registers or sync the job to inspect it. For a job not yet imported, [search the job register](../sync-job-register/SKILL.md).
