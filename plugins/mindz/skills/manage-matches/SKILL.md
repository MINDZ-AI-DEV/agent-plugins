---
name: manage-matches
description: Run a new MINDZ job match, generate a candidate shortlist from a completed match, refresh both, or check progress for a recruiter submission.
---

# Run a match or generate a shortlist

For a request covering several jobs, use [Match selected jobs](../match-selected-jobs/SKILL.md) to keep the selection and receipts separate.

Use the selected workspace for this chat and account. Pass its UUID when the tool takes `tenant_id`; omit it on workspace-specific connections. Discover a workspace only when the target is unresolved. Use the exact Requisition ID; if only a title is known, [find the job](../find-jobs/SKILL.md) first.

- **Run a match:** Use `start_match_run`. It reuses the current profile or analyzes the imported JD when needed; no separate analysis is required. Set `generate_shortlist: true` only when the recruiter requests both. A fresh run preserves earlier results.
- **Track a paired match and shortlist:** Pass the original match run ID as `match_run_selector` to `get_match_run`. Match completion alone does not prove a shortlist was saved. While there is no `shortlistId`, follow the match receipt and its `shortlistStatus`. Report the stage that failed; never submit a separate shortlist to recover the pair.
- **Generate only a shortlist:** Use the requested completed run. If the recruiter means the latest, call `get_match_run` with `match_run_selector: "latest"` and keep the returned `matchRunId`. Call `generate_shortlist` with that ID as `match_run_id` and the current UTC ISO timestamp as `requested_at`. Track the standalone receipt with `get_shortlist`. If the chosen run hasn’t completed, don’t switch runs or start another one.
- **Read without generating:** For existing candidate rankings use [review match evidence](../review-match-evidence/SKILL.md); for a generated shortlist use [read shortlist](../read-shortlist/SKILL.md).

When opening a saved copy from a receipt, pass its `matchRunId`, `shortlistId` and exact `version` to `get_shortlist` as `match_run_id`, `shortlist_id` and `version`. Don’t look up the latest shortlist instead.

For a status update, give the Requisition ID, current stage and receipt so the recruiter can continue with the same run. When a shortlist is saved, offer to open it. For a completed match-only run, offer evidence review or shortlist generation from that run when permitted. Don’t infer that no standalone shortlist exists, suggest a second submission for a paired run, or act on a suggestion without a request.

Use a fresh UUID as `idempotency_key` for new work. If the reply is lost, check the original request in the same workspace and job: for a match or pair the key is the match run ID; for a standalone shortlist the key is the shortlist ID and the original match run ID is also required. A status check never authorizes a submission. Follow the tool’s recovery guidance; retry only to recover authorized work with the original key and arguments, including the original timestamp. Don’t automatically start over on a timeout or failure.
