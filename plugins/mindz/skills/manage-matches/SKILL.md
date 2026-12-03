---
name: manage-matches
description: Run a new MINDZ job match, generate a candidate shortlist from a completed match, refresh both, or check progress for a recruiter submission.
---

# Run a match or generate a shortlist

Use the selected workspace for this chat and account. Pass its UUID when the tool takes `tenant_id`; omit it on workspace-specific connections. Discover a workspace only when the target is unresolved. Use the exact Requisition ID; if only a title is known, [find the job](../find-jobs/SKILL.md) first.

- **Show a shortlist:** [Read the saved result](../read-shortlist/SKILL.md). Do not start a match or generate a shortlist for a read request.
- **Generate or refresh only the shortlist:** Use `get_match` with the requested run ID, or `latest` if no run was specified. Pass the exact completed `matchRunId` to `generate_recruiter_report`, with the current UTC ISO timestamp as `requested_at`. If the latest run is not complete, identify a completed run from history if available; do not silently substitute an older run or start a new one.
- **Run a fresh match:** Call `start_match` for the job. Set `generate_shortlist: true` only when the recruiter requests both. The paired operation returns both IDs; do not also submit a separate report. A refresh creates new results and preserves the earlier ones.

Use the selected workspace’s effective permissions, not the role name, to diagnose a denial: `startMatch` for a match, `generateShortlist` for a shortlist, and both for a paired refresh. Use a fresh UUID as `idempotency_key` for each requested submission. Keep its workspace, job, key, arguments (including the original `requested_at`, when applicable), and returned IDs together.

- **Status only:** Use `get_match` or `get_report_status`. If a read fails with a retryable error, retry the same read once. If it returns `submission_unconfirmed`, report that state and the IDs. A status request never authorizes a submission.
- **Recover an authorized submission:** If the response was lost or the start was unconfirmed, read its status first in the original workspace and job. Use the receipt IDs if available. Without a receipt, call `get_match` with the match submission’s `idempotency_key` as `match_run_id`. For a paired request, use the returned `matchRunId` and reserved `reportId` to check `get_report_status`. For a standalone shortlist, call `get_report_status` with the original `match_run_id` and the shortlist submission’s `idempotency_key` as `report_id`.
- **Submission errors:** Don’t retry automatically. Follow the tool’s recovery instructions, including any status check or recruiter confirmation it requests. For a lost response, retry only if the status check returns `submission_unconfirmed`; a failed read is not confirmation. Never resubmit pending or completed work.
- When a retry is warranted, retry once with the original key and arguments. Never submit a separate shortlist to recover a handoff. If the handoff has stopped with the shortlist start unconfirmed, the original arguments are missing, or a retry doesn’t confirm the start, stop and give the recruiter the known IDs and request reference for their operator.

A receipt is not a finished result. Check the exact match with `get_match` and the exact report with `get_report_status` using its match and report IDs.

- `pending` with `paused: true`: tell the recruiter which step is paused (match, handoff, or shortlist). Give them the match ID and, if present, the shortlist ID for their operator. Do not resubmit.
- Other `pending` receipts: give the IDs for a later status check. A long wait does not establish a pause.

For a completed report, use its saved ranking, scores, and sources. Report a failure or interruption rather than starting replacement work. Leave `operator_managed` reports to the operator. On a non-retryable 404, report the operation and request ID if supplied; do not infer a role, switch workspaces, or retry.
