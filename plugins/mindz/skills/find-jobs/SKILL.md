---
name: find-jobs
description: List jobs in a recruiter's MINDZ workspace or find a job by title or Requisition ID.
---

# Find jobs

Call `list_requisitions` directly. If it takes `tenant_id`, reuse the workspace UUID selected in this chat for the current account, or the one the recruiter explicitly requests. Follow the connector's workspace discovery instructions only if the target is unresolved. A workspace-specific connection needs neither discovery nor a tenant argument.

Pass the recruiter's title or Requisition ID as `q`; omit `q` to browse. To continue, pass `nextCursor` as `after` with the same search and workspace. Don't present a partial page as the full result.

Show the Requisition ID, title when available, and status. If the recruiter wants an active job, use the returned status; a title match may also be closed. An access error is not an empty result or a reason to search another workspace.
