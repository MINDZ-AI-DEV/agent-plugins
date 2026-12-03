---
name: manage-matches
description: Run a new MINDZ job match, generate a candidate shortlist from a completed match, refresh both, or check progress for a recruiter submission.
---

# Run a match or generate a shortlist

Use the selected workspace for this chat and account. Pass its UUID when the tool takes `tenant_id`; omit it on workspace-specific connections. Discover a workspace only when the target is unresolved. Use the exact Requisition ID; if only a title is known, [find the job](../find-jobs/SKILL.md) first.

- **Show a shortlist:** [Read the saved result](../read-shortlist/SKILL.md). Do not start a match or generate a shortlist for a read request.
- **Generate or refresh only the shortlist:** Use `get_match` with the requested run ID, or `latest` if no run was specified. Pass the exact completed `matchRunId` to `generate_recruiter_report`, with the current UTC ISO timestamp as `requested_at`. If the latest run is not complete, identify a completed run from history if available; do not silently substitute an older run or start a new one.
- **Run a fresh match:** Call `start_match` for the job. Set `generate_shortlist: true` only when the recruiter requests both. The paired operation returns both IDs; do not also submit a separate report. A refresh creates new results and preserves the earlier ones.

Use the selected workspace’s effective permissions, not the role name, to diagnose a denial: `startMatch` for a match, `generateShortlist` for a shortlist, and both for a paired refresh. Use a fresh UUID as `idempotency_key` for each requested submission. Keep the workspace, job, key, arguments (including the original timestamp), and returned IDs together. If the response is lost, the receipt is `submission_unconfirmed`, or the error is explicitly retryable, retry only the original submission with the same arguments. Never create a new key just to retry.

A receipt is not a finished result. Check the exact match with `get_match` and the exact report with `get_report_status` using its match and report IDs. If pending, give the IDs for a later status check; no polling is needed to finish the work. For a completed report, use its saved ranking, scores, and sources. Report a failure or interruption rather than starting replacement work. Leave `operator_managed` reports to the operator. On a non-retryable 404, report the operation and request ID if supplied; do not infer a role, switch workspaces, or retry.
