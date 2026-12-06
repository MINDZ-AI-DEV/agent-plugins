---
name: find-jobs
description: Find saved MINDZ jobs by title or Requisition ID, or inspect a saved job’s source Register row.
---

# Find jobs

Use the workspace UUID selected in this chat for the current account, or the one the recruiter explicitly requests, whenever a tool takes `tenant_id`. Follow the connector’s workspace discovery instructions only if the target is unresolved. A workspace-specific connection needs neither discovery nor a tenant argument.

For ordinary job searches, call `list_requisitions` directly. Pass a title or Requisition ID as `q`, and `status: "active"` for open jobs. Use `include_workflow: true` when asked which jobs need attention: it adds profile readiness, the latest match, and the latest saved shortlist reference. A profile revision comparison does not tell you whether the candidate pool changed. Keep the same filters when passing `nextCursor` as `after`; don’t present a partial page as the full result.

Show the Requisition ID, title when available, and status. If the recruiter wants an active job, use the returned status; a title match may also be closed. An access error is not an empty result or a reason to search another workspace.

If the recruiter asks to see a saved job’s live Register row, reuse that job’s `sourceId` in the same workspace. If you don’t have it, read `get_requisition` with the exact Requisition ID. Pass the owning Register’s `sourceId` as `source_id` and the same Requisition ID as `requisition_id` to `inspect_register_requisition`. There’s no need to list Registers or sync the job to inspect it. For a job not yet imported, [search the source Register](../sync-register-job/SKILL.md).
