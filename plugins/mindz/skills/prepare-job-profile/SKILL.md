---
name: prepare-job-profile
description: Check a saved MINDZ job’s requirements, profile readiness or analysis status, or analyze its imported job description without matching candidates.
---

# Check or prepare a job profile

Use the selected workspace and exact Requisition ID, or [choose a saved job](../find-jobs/SKILL.md#choose-a-saved-job). For requirements or readiness, read `get_job`. Distinguish mapped job register requirements from the analyzed profile.

## Check match readiness

For a fresh match, check both fields in `get_job` → `workflow`. A preview never starts work.

- `profileReadiness`: `ready` means the profile can be scored. For `no_saved_profile` or `extraction_unavailable`, a fresh run can analyze a supported imported JD automatically. For `closed`, `incomplete` or `unsupported`, explain the blocker and stop for that job.
- `nextMatch`: report any `candidateRegisterId` restriction. Only explicit `null` means all eligible registers. If `status` is `unavailable`, report `detail` even for a ready profile. If scope is unavailable or absent, don’t start a fresh run.

## Check or start an analysis

To check an existing analysis, use `get_job_analysis` with the original Requisition ID and analysis ID. This only requires `readJobs`. Follow the receipt’s guidance.

When asked to analyze a saved open job without running a match, call `start_job_analysis` with the Requisition ID and a new UUID as `analysis_id`. This requires `startJobAnalysis`. Use the same operation when the JD contents changed at the same document URL. The service can reuse an unchanged profile. A lost response is not a new request.

If still pending, put the status request alone in a fenced text block with the workspace, Requisition ID and analysis ID. Resume with `get_job_analysis`, not another analysis.

The receipt’s `jobRevisionId` and `jobProfileRevisionId` identify the job and profile used by that analysis. Both are null until success, even if an earlier profile exists. If asked whether the result is still current, compare both IDs with `get_job`.

If asked to inspect the source row, pass the receipt’s `jobRegisterId` and `requisitionId` directly to `get_job_register_row` as `job_register_id` and `requisition_id`.

If the recruiter wants a match, follow the [single-job match workflow](../manage-matches/SKILL.md), including the candidate scope check. A separate analysis or sync is not required.
