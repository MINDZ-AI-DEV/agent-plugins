---
name: compare-saved-matches
description: Compare two saved MINDZ matches for the same job, including changes in returned ranks, ratings, recorded evidence, and shortlist inclusion.
---

# Compare two saved matches

Use the selected workspace and Requisition ID. If the recruiter identifies the two runs by date or as “the last two,” resolve them with `list_match_runs`. State both match IDs and timestamps and which is the baseline. Compare only completed runs; do not silently substitute an older run or start a new one.

Ranked evidence requires the workspace’s `readMatchEntries` permission. For one known candidate ID, [look up that candidate](../explain-match-candidate/SKILL.md) in each exact run. For a ranking comparison, page `list_match_entries` separately for each run, carrying each run’s own cursor. Join by candidate ID, never by name, rank, or profile revision. Show old → new rank and rating; label a one-sided entry “not returned in the other run” only after reading all relevant pages. Identify changes in scored profile revisions or recorded evidence without guessing why a score changed. A missing entry is not a rejection.

For a shortlist comparison, find the reports with `list_shortlist_versions` and read each with `get_report_status` using its match ID, report ID, and version. Compare what the reports show, such as the number of shortlisted candidates. Only if individual movement is requested and ranked evidence is accessible, map each report’s original ranks to candidate IDs using that same run’s entries. Without that access, explain that individual movement cannot be verified; do not match people by name or rank. If a report cannot be read, mark inclusion unknown. Do not create or publish another report.
