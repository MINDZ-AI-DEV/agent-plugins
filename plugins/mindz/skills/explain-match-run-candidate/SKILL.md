---
name: explain-match-run-candidate
description: Explain one candidate’s MINDZ ranking or shortlist inclusion, or draft interview questions from the job requirements and gaps recorded in that match.
---

# Explain a candidate’s ranking in a match run

Use the selected job or [choose a saved job](../find-jobs/SKILL.md#choose-a-saved-job). Reuse the selected completed match and candidate IDs. For “latest,” call `get_match_run` with `match_run_selector: "latest"` and keep the returned `matchRunId`. If the run is unclear, offer dates from `list_match_runs`. For a numbered choice or missing candidate ID, [resolve the selection](../review-match-evidence/SKILL.md#select-candidates) within that run. Never infer identity from a name or profile revision ID.

Reuse the selected evidence when it answers the question. Otherwise call `get_match_run_candidate` with `requisition_id`, `match_run_id`, and `candidate_id`. For a particular shortlist, pass its `shortlist_id` from the same run and the selected `version` when available. For a returned entry, explain its saved rank and rating using the recorded evidence and gaps. Attribute quoted evidence to the source cited by that assessment. A gap means evidence was not recorded, not that the person lacks the skill.

For interview preparation, draft neutral, job-related questions in chat. For each, identify the requirement and what the interviewer should clarify, then ask for a concrete example and outcome. Use that candidate’s recorded gaps or partial evidence, not assumptions about personal circumstances. If no gaps are recorded, label any broader role questions as such. Don’t contact the candidate or schedule an interview.

Check the premise first: report shortlist inclusion separately from ranking. `not_returned` does not explain why a person was absent. `not_included` applies to the identified shortlist only; `unknown` does not establish exclusion. Don’t present a scoring gap as the reason for exclusion unless the record says so. Name the match and, for an inclusion claim, the shortlist and version checked.

Only make an inclusion claim for the selected version when `shortlist.version` matches it. Otherwise, say inclusion could not be verified. Do not substitute another copy or generate a new shortlist.

If only [ranked match run entries](../review-match-evidence/SKILL.md) are available, look for the exact candidate ID on the same run. A partial page cannot establish absence, and a rank alone does not establish shortlist inclusion.
