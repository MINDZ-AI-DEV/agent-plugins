---
name: find-jobs
description: List jobs in a recruiter's MINDZ workspace or find a job by title or Requisition ID.
---

# Find jobs

Use the MINDZ connector. Follow its `list_workspaces` instructions before the first read: finish paging (even past an empty page), use the only workspace, or ask which to use if there are several. If none are available, stop.

Call `list_requisitions` with the selected workspace's `tenantId` as `tenant_id`. Pass the recruiter's title or Requisition ID as `q`; omit `q` to browse. To continue, pass `nextCursor` as `after` with the same search and workspace. Don't present a partial page as the full result.

Show the Requisition ID, title when available, and status. If the recruiter wants an active job, use the returned status; a title match may also be closed. An access error is not an empty result or a reason to search another workspace.
