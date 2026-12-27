---
name: compare-saved-matches
description: Compare two saved MINDZ matches for the same job, including changes in returned ranks, ratings, recorded evidence, and shortlist inclusion.
---

# Compare two saved matches

Use the selected workspace and Requisition ID. Resolve dates or “the last two” with `list_match_runs`. With exact run IDs, use `createdAt` from the evidence or shortlist history instead of listing runs just for timestamps. Compare only completed runs; do not silently substitute an older run or start a new one.

State both match run IDs and timestamps and identify the baseline. Flag differences in the runs’ `jobRevisionId` or `jobProfileRevisionId` before interpreting rank changes. A missing profile ID means the comparison of job profiles is unknown.

Ranked evidence requires the workspace’s `readMatchRunEntries` permission. For one known candidate ID, [look up that candidate](../explain-match-run-candidate/SKILL.md) in each exact run. For a ranking comparison, page `list_match_run_entries` separately for each run, carrying each run’s own cursor. Join by candidate ID, never by name, rank, or profile revision. Show old → new rank and rating; label a one-sided entry “not returned in the other run” only after reading all relevant pages. Identify changes in scored profile revisions or recorded evidence without guessing why a score changed. A missing entry is not a rejection.

For a shortlist comparison, find each match run's shortlists with `list_shortlists` and its match run ID, then read each with `get_shortlist` using its match run ID, shortlist ID, and version. Compare what the shortlists show, such as the number of shortlisted candidates. Only if individual movement is requested and ranked evidence is accessible, map each shortlist’s original ranks to candidate IDs using that same run’s entries. Without that access, explain that individual movement cannot be verified; do not match people by name or rank. If a shortlist cannot be read, mark inclusion unknown. Do not create or publish another shortlist.
