---
name: review-match-evidence
description: Review a saved MINDZ match run’s candidate rankings, requirement evidence, and gaps, even before a shortlist exists.
---

# Review a saved match

For [one candidate](../explain-match-candidate/SKILL.md) or a [comparison of two saved runs](../compare-saved-matches/SKILL.md), use the corresponding workflow.

Stay in the selected workspace and job. Use the requested match ID; for the latest run, resolve `latest` with `get_match` and keep the returned `matchRunId`. For history or comparison, use `list_match_runs` and select the runs the recruiter meant. Do not substitute an older run for an unfinished one.

For a completed run, call `list_match_entries` with its exact `match_run_id` and `requisition_id`. For additional ranks, pass the returned `nextCursor` as `after` on that same run. Preserve each saved rank and rating; tie explanations to the returned evidence, gaps, and requirement assessments. A gap in recorded evidence is not proof the candidate lacks a qualification. Do not re-score candidates or infer why an unlisted candidate was excluded.

Ranked evidence requires the workspace’s `readMatchEntries` permission. A request for a [saved shortlist](../read-shortlist/SKILL.md) is a different read; it does not require generating a report or running another match.
