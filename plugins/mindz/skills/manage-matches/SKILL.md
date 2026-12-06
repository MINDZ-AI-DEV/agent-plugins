---
name: manage-matches
description: Run a new MINDZ job match, generate a candidate shortlist from a completed match, refresh both, or check progress for a recruiter submission.
---

# Run a match or generate a shortlist

For a request covering several jobs, use [Match selected jobs](../match-selected-jobs/SKILL.md) to keep the selection and receipts separate.

Use the selected workspace for this chat and account. Pass its UUID when the tool takes `tenant_id`; omit it on workspace-specific connections. Discover a workspace only when the target is unresolved. Use the exact Requisition ID; if only a title is known, [find the job](../find-jobs/SKILL.md) first.

- **Run a match:** Use `start_match`. It reuses the current profile or analyzes the imported JD when needed; no separate analysis is required. Set `generate_shortlist: true` only when the recruiter requests both. A fresh run preserves earlier results.
- **Track a paired match and shortlist:** Use `get_match` with the original match ID. Match completion alone does not prove a report was saved. While there is no `reportId`, follow the match receipt and its shortlist status. When a report ID is returned, use `get_report_status` with both IDs to open or check that exact report. Report the stage that failed; never submit a separate shortlist to recover the pair.
- **Generate only a shortlist:** Use the requested completed run. If the recruiter means the latest, resolve it with `get_match` and keep the exact `matchRunId`. Call `generate_recruiter_report` with that ID and the current UTC ISO timestamp as `requested_at`. Track the standalone receipt with `get_report_status`. If the chosen run hasn’t completed, don’t switch runs or start another one.
- **Read without generating:** For existing candidate rankings use [review match evidence](../review-match-evidence/SKILL.md); for a generated report use [read shortlist](../read-shortlist/SKILL.md).

Use a fresh UUID as `idempotency_key` for new work. If the reply is lost, check the original request in the same workspace and job: for a match or pair the key is the match ID; for a standalone shortlist the key is the report ID and the original match ID is also required. A status check never authorizes a submission. Follow the tool’s recovery guidance; retry only to recover authorized work with the original key and arguments, including the original timestamp. Don’t automatically start over on a timeout or failure.
