---
name: sync-job-register
description: Find live MINDZ job register rows, identify requisitions missing from the workspace, preview a row or sync selected jobs or the whole register.
---

# Find or sync job register rows

Work in the selected workspace. Use the specified job register ID, or reuse the saved job’s `jobRegisterId` from `list_jobs` or `get_job`. Only use `list_job_registers` if the job register is unknown. If several could be the intended source, resolve that choice before syncing.

For a row preview without a selected job, ask for a title or Requisition ID. Search the live source with `list_job_register_rows` and `q` when needed, even for jobs not yet imported. Offer matching titles and IDs if ambiguous. Pair the page’s `jobRegisterId` with the row’s `requisitionId`; another register may contain the same Requisition ID. If both IDs are known, go straight to `get_job_register_row` with `job_register_id` and `requisition_id`. Explain what the row would do using the returned state and detail. A request to find, inspect, or preview a row ends here.

## Find unimported jobs

Compare `list_job_register_rows` with `list_jobs` in the same workspace. Apply any search to the live rows only: saved titles may differ and closed jobs still count. Follow each list’s own `nextCursor` as `after` until null, keeping its filters. Label incomplete results as partial.

Match by `jobRegisterId` and exact `requisitionId`, not title. Check unmatched IDs with `get_job_register_row` before listing them as new. Only `state: "new"` qualifies. Separate reopenings, ownership conflicts and rows needing attention; use `location` for rows without a usable ID. Show titles and IDs and offer to sync selected jobs. A comparison or selection alone never starts a sync.

## Sync jobs

For each job the recruiter asks to sync, check `get_job_register_row` first. Submit only ready rows, each with its exact `requisition_id`. Omit `requisition_id` only when the recruiter asks to sync the whole job register: that imports every row, including other people’s edits. Call `start_job_register_sync` with the job register ID and a fresh UUID as `sync_id` for each new sync. Keep each receipt.

If the response is lost or the sync is pending, check `get_job_register_sync` with the same job register and sync ID, without `outcome` or `after`. While pending, recheck at intervals even if `nextCursor` is `null`. If still pending when you stop, return the receipt and put the status request alone in a fenced text block naming the workspace, job register ID and sync ID.

Follow the tool’s recovery instructions. For an authorized retry, keep the original scope (same `requisition_id` or whole register) and reuse the original sync ID unless the tool explicitly requires a new one.

Once `status` is `complete`, use the first completed page or start from the beginning with an `outcome` filter. Pass each `nextCursor` as `after` until it is `null`, keeping the same filter even across empty pages. Summarize actual row outcomes: completion alone does not mean a job was updated. Missing rows are reported, not removed.

Sync copies the mapped fields into MINDZ, and every synced job stays active. It does not edit the job register, analyze the JD, or start a match run. For a successfully imported job, offer to [check its requirements](../prepare-job-profile/SKILL.md) using the same Requisition ID. For a row needing attention, follow the receipt’s guidance instead.
