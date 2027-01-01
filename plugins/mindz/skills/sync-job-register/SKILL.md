---
name: sync-job-register
description: List, preview or configure MINDZ job registers, choose a Drive account, find live or unimported jobs, or sync selected jobs or a whole register.
---

# Job registers

Work in the selected workspace. Use the specified job register ID or the saved job’s `jobRegisterId` from `list_jobs` or `get_job`. To list or identify registers, use `list_job_registers` and follow `nextCursor` as `after` for more. Show the name, ID and inspection link (`url`) when available. Resolve ambiguous sources before acting. For `type: "upload"`, use `list_jobs` for saved jobs; live reads and sync require Drive.

## Preview or configure a register

Workspace admins with `configureJobRegister` can preview a saved register with just its `job_register_id`. For a proposal, supply `name`, the original Drive `url` (not the inspection link), worksheet selection and `mapping`.

- **Create:** Omit `job_register_id` on both preview and save. MINDZ assigns the ID on save, even for the same file. If confirmation is lost, check the list and saved configuration before trying again.
- **Edit:** Include the saved `job_register_id` on both preview and save and keep the same Drive file.

Select one worksheet by `sheet_id`, exact `sheet_name` or native Sheets `gid`. Omit selectors for CSV. A Sheets `range` excludes the tab name. Map `requisition_id`, `title`, `document_url` and `status` to exact column headers.

Saving replaces the entire setup, even for a one-column edit. Before editing, use `get_job_register_configuration` and preserve unchanged settings, including the tab, range and optional mappings. Pass `requisitionId` and `documentUrl` as `requisition_id` and `document_url`. Ask if anything is missing.

- **Check only:** `preview_job_register` reads the source and checks the mapping without saving or opening linked JDs. Keep the same inputs when paging: `nextCursor` goes to `after`, `nextMissingCursor` to `missing_after`.
- **Save only when requested:** `configure_job_register` validates and saves the shared setup for future syncs. Return the register ID. Neither operation imports jobs.

## Choose a personal Drive account

Let MINDZ use the saved or sole account automatically. If a choice is needed, call `list_drive_accounts` and ask which to use. For a preview, pass `drive_account_id` directly to `preview_job_register` for this check only.

Only with approval to save the choice for future register and linked JD reads, call `configure_job_register_account` with the saved `job_register_id` and the chosen `driveAccountId` as `drive_account_id`. Saving doesn’t verify file access or affect other users.

## Inspect a row

For a row preview without a selected job, ask for a title or Requisition ID. Search the live source with `list_job_register_rows` and `q` when needed, even for jobs not yet imported. Offer matching titles and IDs if ambiguous. Pair the page’s `jobRegisterId` with the row’s `requisitionId`; another register may contain the same Requisition ID. If both IDs are known, go straight to `get_job_register_row` with `job_register_id` and `requisition_id`. Explain what the row would do using the returned state and detail. A request to find, inspect, or preview a row ends here.

## Find unimported jobs

Compare `list_job_register_rows` with `list_jobs` in the same workspace. Apply any search to the live rows only: saved titles may differ and closed jobs still count. Follow each list’s own `nextCursor` as `after` until null, keeping its filters. Label incomplete results as partial.

Match by `jobRegisterId` and exact `requisitionId`, not title. Check unmatched IDs with `get_job_register_row` before listing them as new. Only `state: "new"` qualifies. Separate reopenings, ownership conflicts and rows needing attention; use `location` for rows without a usable ID. Show titles and IDs and offer to sync selected jobs. A comparison or selection alone never starts a sync.

## Sync jobs

Use `list_job_register_imports` with `job_register_id` for history. Follow `nextCursor` as `after` even across empty pages. Check any receipt with `get_job_register_import` using `importId` as `import_id`. The register ID is optional for status.

To find a lost sync ID, match `mode: "sync"`, `createdAt` and the original `requisitionId` (null for the whole register). History includes operator syncs and doesn't identify the initiator. If unsure, show the possible attempts and ask. Never retry an operator import as a sync.

For each job the recruiter asks to sync, check `get_job_register_row` first. Submit only ready rows, each with its exact `requisition_id`. Omit `requisition_id` only when the recruiter asks to sync the whole job register: that imports every row, including other people’s edits. Call `start_job_register_sync` with the job register ID and a fresh UUID as `sync_id` for each new sync. Keep each receipt.

If the response is lost or the sync is pending, check `get_job_register_import` with the original `sync_id` as `import_id`, without `outcome` or `after`. While pending, recheck at intervals even if `nextCursor` is `null`. If still pending when you stop, return the receipt and put the status request alone in a fenced text block naming the workspace and import ID.

Only the initiator can resume a pending Drive sync through the original interface. For an authorized retry, follow the tool’s recovery instructions. Keep the same job register and original scope (same `requisition_id` or whole register) and reuse the original sync ID unless the tool explicitly requires a new one.

Once `status` is `complete` or `failed`, read from the first page of that final status. Pass each `nextCursor` as `after` until it is `null`, keeping the same `outcome` filter if used. Report row outcomes separately from the overall status: a completed import can have failed rows, and a failed import can have saved jobs. Missing rows are reported, not removed.

Sync copies the mapped fields into MINDZ, and every synced job stays active. It does not edit the job register, analyze the JD, or start a match run. For a successfully imported job, offer to [check its requirements](../prepare-job-profile/SKILL.md) using the same Requisition ID. For a row needing attention, follow the receipt’s guidance instead.
