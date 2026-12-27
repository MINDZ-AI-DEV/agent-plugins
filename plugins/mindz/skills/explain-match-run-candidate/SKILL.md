---
name: explain-match-run-candidate
description: Explain one identified candidate’s saved ranking, supporting evidence, gaps, or inclusion in a particular MINDZ shortlist without rerunning the match.
---

# Explain a candidate’s ranking in a match run

Use the selected workspace, exact Requisition ID, completed match run ID, and candidate ID. For “latest,” call `get_match_run` with `match_run_selector: "latest"` and keep the returned `matchRunId`. A candidate ID is not a profile revision ID; if identity is ambiguous, ask for the candidate ID rather than guessing from a name.

Call `get_match_run_candidate` with `requisition_id`, `match_run_id`, and `candidate_id`. For a particular shortlist, pass its `shortlist_id` from the same run and the selected `version` when available. For a returned entry, explain its saved rank and rating using the recorded evidence and gaps. Attribute quoted evidence to the source cited by that assessment. A gap means evidence was not recorded, not that the person lacks the skill.

Report ranking and shortlist inclusion separately. `not_returned` does not explain why a person was absent. `not_included` applies to the identified shortlist only; `unknown` does not establish exclusion. Name the match and, for an inclusion claim, the shortlist and version checked.

Only make an inclusion claim for the selected version when `shortlist.version` matches it. Otherwise, say inclusion could not be verified. Do not substitute another copy or generate a new shortlist.

If only [ranked match run entries](../review-match-evidence/SKILL.md) are available, look for the exact candidate ID on the same run. A partial page cannot establish absence, and a rank alone does not establish shortlist inclusion.
