---
name: prepare-job-profile
description: Check a saved MINDZ job’s requirements and profile readiness, or analyze its imported job description without matching candidates.
---

# Check or prepare a job profile

Use the selected workspace and exact Requisition ID, or [choose a saved job](../find-jobs/SKILL.md#choose-a-saved-job). For “is this ready to match?” or “what are the requirements?”, read `get_job`. Report `workflow.profileReadiness` and distinguish mapped job register requirements from the analyzed profile. Reading readiness does not require starting analysis.

When asked to analyze a saved open job without running a match, call `start_job_analysis` with the Requisition ID and a new UUID as `analysis_id`. This is also the preparation step when the JD contents changed at the same document URL. The service can reuse an unchanged profile. Track the same job and analysis ID with `get_job_analysis`. Follow the receipt if analysis does not complete; a lost response is not a new request.

If still pending, put the status request alone in a fenced text block with the workspace, Requisition ID and analysis ID. Resume with `get_job_analysis`, not another analysis.

The receipt’s `jobRevisionId` and `jobProfileRevisionId` identify the job and profile used by that analysis. Both are null until success, even if an earlier profile exists. If asked whether the result is still current, compare both IDs with `get_job`.

If asked to inspect the source row, pass the receipt’s `jobRegisterId` and `requisitionId` directly to `get_job_register_row` as `job_register_id` and `requisition_id`.

For a readiness check, explain the next step without taking it. If an open job has no saved profile, a match can analyze a supported imported JD. If the profile is incomplete or unsupported, point out what needs review instead of recommending a run.

If the recruiter wants a [match](../manage-matches/SKILL.md), use `start_match_run` directly: it can analyze the imported JD if needed. Do not routinely run a separate analysis or sync first.
