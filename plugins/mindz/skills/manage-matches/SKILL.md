---
name: manage-matches
description: Run a MINDZ job match, generate a shortlist from a completed match, refresh both, check progress or monitor an existing request until it finishes.
---

# Run a match or generate a shortlist

For “which jobs should I rematch?”, use the [read-only job review](../find-jobs/SKILL.md#jobs-needing-attention). For a request to match several jobs, use [Match selected jobs](../match-selected-jobs/SKILL.md) to keep the selection and receipts separate.

Use the selected workspace for this chat and account. Pass its UUID when the tool takes `tenant_id`; omit it on workspace-specific connections. Discover a workspace only when the target is unresolved. If the job is unclear, [choose a saved job](../find-jobs/SKILL.md#choose-a-saved-job). With no action specified, offer a status check, not a submission.

- **Run a match:** Before a fresh run, [check readiness and candidate scope](../prepare-job-profile/SKILL.md#check-match-readiness). A saved run keeps its scope. If the previous attempt never saved a run, recheck the current scope before retrying. Use `start_match_run` without a separate analysis. Set `generate_shortlist: true` only when the recruiter requests both. A fresh run preserves earlier results.
- **Check a match:** Pass the original match run ID as `match_run_selector` to `get_match_run`; use `"latest"` only when requested. For a paired shortlist, follow the receipt’s `shortlistStatus` while there is no `shortlistId`. Match completion alone does not prove a shortlist was saved. Report the stage that failed; never submit a separate shortlist to recover the pair.
- **Generate only a shortlist:** Use the requested completed run. If the recruiter means the latest, call `get_match_run` with `match_run_selector: "latest"` and keep the returned `matchRunId`. Call `generate_shortlist` with that ID as `match_run_id` and the current UTC ISO timestamp as `requested_at`. Track the standalone receipt with `get_shortlist`. If the chosen run hasn’t completed, don’t switch runs or start another one.
- **Read without generating:** For existing candidate rankings use [review match evidence](../review-match-evidence/SKILL.md); for a generated shortlist use [read shortlist](../read-shortlist/SKILL.md).

When opening a saved copy from a receipt, pass its `matchRunId`, `shortlistId` and exact `version` to `get_shortlist` as `match_run_id`, `shortlist_id` and `version`. Don’t look up the latest shortlist instead.

Use a fresh UUID as `idempotency_key` for new work. If the reply is lost, check the original request in the same workspace and job: for a match or pair the key is the match run ID; for a standalone shortlist the key is the shortlist ID and the original match run ID is also required. A status check never authorizes a submission. Follow the tool’s recovery guidance; retry only to recover authorized work with the original key and arguments, including the original timestamp. Don’t automatically start over on a timeout or failure.

## Status and follow-up

Lead with the Requisition ID and title if known. Show match and shortlist progress separately, for example “Match complete · Shortlist pending”. Keep operation IDs and version together in the receipt. For a wider [job overview](../find-jobs/SKILL.md#jobs-needing-attention), distinguish the job’s latest links from the run being tracked.

If work is pending, put each follow-up in its own fenced text block using actual values: “In MINDZ workspace {workspace}, check match {matchRunId} for {requisitionId} without starting new work.” Use the workspace UUID when known. Mention the paired shortlist when requested. For a standalone shortlist, include its `shortlistId`, original `matchRunId` and any returned version.

When a shortlist is saved, offer to open it. For a completed match-only run, offer evidence review or shortlist generation from that run when permitted. Don’t infer that no standalone shortlist exists, suggest a second submission for a paired run, or act on a suggestion without a request.

## Monitor on request

“Has it finished?” means one check. For “let me know when it’s ready”, agree on the target, interval and deadline if missing. Use the client’s in-chat scheduler or Claude Code session scheduling only if it can check MINDZ and cancel the watch. Otherwise give the manual follow-up above. Don’t claim monitoring is active without confirmation.

Give the scheduler the original workspace, Requisition ID, receipt IDs, requested finish point and fixed deadline. Each check only reads `get_match_run` by ID for a match or pair, or `get_shortlist` with both IDs for a standalone shortlist. Never follow `latest`, resubmit, or create another watch from a scheduled check. Keep candidate details out of notifications.

Check the deadline before each read. If waiting for a paired shortlist, keep checking while generation is pending even if the match is complete. Cancel this watch on success, failure, loss of access, required intervention, timeout or a stop request. Report the last confirmed state and any cancellation failure. Stopping a watch doesn’t cancel the underlying work.
