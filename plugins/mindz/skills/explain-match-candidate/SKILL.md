---
name: explain-match-candidate
description: Explain one identified candidate’s saved ranking, supporting evidence, gaps, or inclusion in a particular MINDZ shortlist without rerunning the match.
---

# Explain one candidate’s match

Use the selected workspace, exact Requisition ID, completed match ID, and candidate ID. For “latest,” resolve the match with `get_match` and keep its returned ID. A candidate ID is not a profile revision ID; if identity is ambiguous, ask for the candidate ID rather than guessing from a name.

Call `get_match_candidate` with `requisition_id`, `match_run_id`, and `candidate_id`. If asked about a particular shortlist, pass its `report_id` from the same run. For a returned entry, explain its saved rank and rating using the recorded evidence and gaps. Attribute quoted evidence to the source cited by that assessment. A gap means evidence was not recorded, not that the person lacks the skill.

Report ranking and shortlist inclusion separately. `not_returned` does not explain why a person was absent. `not_included` applies to the identified report only; `unknown` does not establish exclusion. Name the match and, for an inclusion claim, the report and version checked.

If the connection does not offer `get_match_candidate`, use [ranked match entries](../review-match-evidence/SKILL.md) for the same run and look for the exact candidate ID. A partial page cannot establish absence.

If the recruiter selected a shortlist version, use the tool’s inclusion result only when `shortlist.version` matches it. If the version differs or is missing, or you only have ranked entries, read [that report](../read-shortlist/SKILL.md) with `get_report_status` using the original match ID, report ID, and selected version. Compare the candidate’s verified match rank with the report’s original ranks. If the selected version is unavailable, say its inclusion could not be verified; do not use a replacement or generate another report.
