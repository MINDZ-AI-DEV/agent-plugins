---
name: sync-job-register
description: Find or check a job in a live MINDZ job register, including a job not yet imported, or sync one selected row or the whole job register into the workspace.
---

# Find or sync job register rows

Work in the selected workspace. Use the specified job register ID, or reuse the saved job’s `jobRegisterId` from `list_jobs` or `get_job`. Only use `list_job_registers` if the job register is unknown. If several could be the intended source, resolve that choice before syncing.

Search the live source with `list_job_register_rows` and `q` when needed. Pair the page’s `jobRegisterId` with the row’s `requisitionId`; another register may contain the same Requisition ID. If both IDs are known, go straight to `get_job_register_row` with `job_register_id` and `requisition_id`. Explain what the row would do using the returned state and detail. A request to find, inspect, or preview a row ends here.

Sync with `start_job_register_sync`, the job register ID and a fresh UUID as `sync_id`, and keep that ID. To update one job, first get the row with `get_job_register_row`; when it says the row is ready, pass its exact Requisition ID as `requisition_id`. Omit `requisition_id` only when the recruiter asks to sync the whole job register: that imports every row, including other people’s edits.

If the response is lost or the sync is pending, check `get_job_register_sync` with the same job register and sync ID, without `outcome` or `after`. While pending, recheck at intervals even if `nextCursor` is `null`. If still pending when you stop, return the receipt, not a final summary. Retry only with the original sync ID and the same `requisition_id`, or its absence.

Once `status` is `complete`, use the first completed page or start from the beginning with an `outcome` filter. Pass each `nextCursor` as `after` until it is `null`, keeping the same filter even across empty pages. Summarize actual row outcomes: completion alone does not mean a job was updated. Missing rows are reported, not removed.

Sync copies the mapped fields into MINDZ, and every synced job stays active. It does not edit the job register, analyze the JD, or start a match run. For a successfully imported job, offer to [check its requirements](../prepare-job-profile/SKILL.md) using the same Requisition ID. For a row needing attention, follow the receipt’s guidance instead.
