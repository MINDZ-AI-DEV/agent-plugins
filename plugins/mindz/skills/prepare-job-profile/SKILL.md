---
name: prepare-job-profile
description: Check a saved MINDZ job’s requirements and profile readiness, or analyze its imported job description without matching candidates.
---

# Check or prepare a job profile

Use the selected workspace and exact Requisition ID. For “is this ready to match?” or “what are the requirements?”, read `get_requisition`. Report `profileReadiness` and distinguish mapped Register requirements from the analyzed profile. Reading readiness does not require starting analysis.

When asked to analyze a saved open job without running a match, call `analyze_imported_job` with the Requisition ID and a new UUID as `analysis_id`. This is also the preparation step when the JD contents changed at the same document URL. The service can reuse an unchanged profile. Track the same job and analysis ID with `get_job_analysis`; use the returned profile revision on completion. Follow the receipt if analysis does not complete; a lost response is not a new request.

If the recruiter wants a [match](../manage-matches/SKILL.md), use `start_match` directly: it can analyze the imported JD if needed. Do not routinely run a separate analysis or sync first.
