---
name: review-match-evidence
description: Review ranked evidence or compare candidates side by side against the same requirements in one saved MINDZ match, even before a shortlist exists.
---

# Review a saved match

For [one candidate or interview questions](../explain-match-run-candidate/SKILL.md) or a [comparison of two saved runs](../compare-saved-matches/SKILL.md), use the corresponding workflow.

Use the selected job or [choose a saved job](../find-jobs/SKILL.md#choose-a-saved-job). Keep the requested match run ID; for the latest run, call `get_match_run` with `match_run_selector: "latest"` and keep the returned `matchRunId`. If the run is unclear, offer dates and statuses from `list_match_runs` before fetching candidate evidence. Do not substitute an older run for an unfinished one.

## Select candidates

Resolve “candidates 2 and 5” against the list the recruiter saw in this workspace, job and completed run. Keep each `candidateId` with the run ID. A shortlist position can differ from its original match rank: use the selected saved row’s `rank` to find the corresponding entry in that run. If the list or numbering is ambiguous, ask which was intended. Never identify people by name or transfer ranks across runs.

Reuse entries from the same account, workspace and run. For missing evidence with a known candidate ID, use `get_match_run_candidate`. For rankings, call `list_match_run_entries` with the exact `match_run_id` and `requisition_id`, following `nextCursor` as `after` until the requested ranks are found or the list ends. If an entry can’t be verified, say so instead of substituting someone else.

## Review or compare

Preserve each saved rank and rating. For a comparison, show one row per job requirement with the selected candidates’ recorded evidence and gaps side by side. Cite the source for each quoted fact. Use the run’s assessments, not a newer job profile. A gap in recorded evidence is not proof the candidate lacks a qualification. Do not re-score candidates or infer why an unlisted candidate was excluded.

Ranked evidence requires the workspace’s `readMatchRunEntries` permission. A request for a [saved shortlist](../read-shortlist/SKILL.md) is a different read; it does not require generating a shortlist or running another match.

When a ranking merits a closer look, offer to explain a specific entry. Reuse its candidate ID and this match run ID if the recruiter follows up, even if a newer match has since finished.
