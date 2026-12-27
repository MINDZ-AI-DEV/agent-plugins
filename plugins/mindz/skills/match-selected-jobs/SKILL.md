---
name: match-selected-jobs
description: Plan or run fresh matches for several selected MINDZ jobs in one workspace, optionally generating a shortlist for each requested job.
---

# Match selected jobs

Keep the selected workspace. Use exact Requisition IDs already supplied; use [Find jobs](../find-jobs/SKILL.md) to resolve titles or a filter such as “all open jobs.” Finish paging a filter before treating it as the selection. Count each job once. If a title is ambiguous, resolve it before submitting any work.

For a preview, show the selected jobs and which would get a new match or a new shortlist, then stop. For execution, use the selection and actions the recruiter authorized; ask if either is unclear. If they only want shortlists from existing matches, use those completed runs instead of starting new ones.

Use the [single-job match workflow](../manage-matches/SKILL.md) for each selected job in turn: one fresh idempotency key per job, with `generate_shortlist: true` only for jobs where both were requested. Keep each Requisition ID with its match run ID and, when available, its shortlist ID and version. A pending receipt is not a finished result.

If a submission fails or its outcome is uncertain, stop before submitting the remaining jobs. Report which jobs have receipts, which one needs checking, and which were not submitted. Resume from the original receipt and the tool’s guidance; never replay the whole selection to recover one job.
