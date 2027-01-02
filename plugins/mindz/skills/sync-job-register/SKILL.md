---
name: sync-job-register
description: List, preview or configure MINDZ job registers, choose a Drive account, find live or unimported jobs, or sync selected jobs or a whole register.
---

# Job registers

Use `list_job_registers` in the selected workspace. Filter by `job_register_id` for one register or by `url` when given a Drive link. Use the specified ID or the saved job’s `jobRegisterId` from `list_jobs` or `get_job`. Show the name, `jobRegisterId` and inspection link (`url`) when available.

For a Drive link or a complete list, keep the same filter and pass `nextCursor` as `after` until null, even after an empty page. Several registers can use one file. Resolve any ambiguity before selecting one.

For `type: "upload"`, use `list_jobs` for saved jobs; live reads and sync require Drive.

## Preview or configure a register

Preview and save require `configureJobRegister`. Preview a saved register with just its `job_register_id`. For a proposal, supply the original Drive `url` (not the inspection link) and any worksheet selection or `mapping` overrides. Ask for `name` only when saving.

- **Create:** Omit `job_register_id` on both preview and save. MINDZ assigns the ID on save, even for the same file. If confirmation is lost, check the list and saved configuration before trying again.
- **Edit:** Include the saved `job_register_id` on both preview and save and keep the same Drive file.

Select one worksheet by `sheet_id`, exact `sheet_name` or native Sheets `gid`. With no selector and no `gid`, **all tabs** are included. Preview before the first full sync of an unselected workbook: archived tabs can reopen jobs. Ask if the intended scope is unclear. CSV is one table. A Sheets `range` excludes the tab name.

Preview shows the resolved `mapping`. Standard headers are inferred. Override unclear columns with exact names (`requisition_id`, `title`, `document_url`, optional `status`). Check duplicate Requisition IDs across tabs.

Saving replaces the entire setup, even for a one-column edit. Before editing, use `get_job_register_configuration` and preserve unchanged settings, including the tab, range and optional mappings. Copy `format` only if returned by the saved configuration, never from preview: omission means automatic detection. Pass `requisitionId` and `documentUrl` as `requisition_id` and `document_url`. Ask if anything is missing.

- **Check only:** `preview_job_register` checks the mapping without saving or opening linked JDs. Keep the same setup and account. Page through rows with `nextCursor` as `after`. For missing jobs, replace `after` with `missing_after` using `nextMissingCursor`. Never send both. A null `missing` is not an empty list.
- **Save only when requested:** `configure_job_register` validates and saves the shared setup for future syncs. Return the register ID. Neither operation imports jobs.

## Choose a personal Drive account

Live reads and a personal Drive choice use `readJobRegisterRows`. Let MINDZ use the saved or sole account. If a choice is needed, call `list_drive_accounts` and ask which to use. For a preview, pass `drive_account_id` directly to `preview_job_register` for this check only.

Only with approval to save the choice for future register and linked JD reads, call `configure_job_register_account` with the saved `job_register_id` and the chosen `driveAccountId` as `drive_account_id`. Saving doesn’t verify file access or affect other users.

## Inspect a row

For any `list_job_register_rows` search, surface the `warning` when rows were skipped, even with no matches. Do not sum `skippedRowCount` across pages.

For a row preview without a selected job, ask for a title or Requisition ID. Search the live source with `list_job_register_rows` and `q` when needed, even for jobs not yet imported. Offer matching titles and IDs if ambiguous. Pair the page’s `jobRegisterId` with the row’s `requisitionId`; another register may contain the same Requisition ID. If both IDs are known, go straight to `get_job_register_row` with `job_register_id` and `requisition_id`. Explain what the row would do using the returned state and detail. A request to find, inspect, or preview a row ends here.

## Find unimported jobs

Compare `list_job_register_rows` with `list_jobs` in the same workspace. Apply any search to the live rows only: saved titles may differ and closed jobs still count. Follow each list’s own `nextCursor` as `after` until null, keeping its filters. Label incomplete results as partial.

Match by `jobRegisterId` and exact `requisitionId`, not title. Check unmatched IDs with `get_job_register_row` before listing them as new. Only `state: "new"` qualifies. Separate reopenings, ownership conflicts and rows needing attention; use `location` for rows without a usable ID. Show titles and IDs and offer to sync selected jobs. A comparison or selection alone never starts a sync.

## Sync jobs

For the latest status, use `latestImport` from the register list. It may predate a configuration change; null means no current receipt. For history, use `list_job_register_imports` with `job_register_id`. Follow `nextCursor` as `after` even across empty pages. Check any receipt with `get_job_register_import` using `importId` as `import_id`. The register ID is optional for status.

If the submission response is lost, check history before resubmitting. Match `mode: "sync"`, `startedAt` and the original `requisitionId` (null for the whole register). History includes operator syncs and doesn't identify the initiator. If unsure, show the possible attempts and ask. Never retry an operator import as a sync.

For each job the recruiter asks to sync, check `get_job_register_row` first. Submit only ready rows, each with its exact `requisition_id`. One row requires `syncJobRegisterRow`. Omit the row selector only for an explicitly requested full sync (`syncJobRegister`), which includes other people’s edits. Call `start_job_register_sync` with the job register ID. Keep the returned `importId` for each sync.

For a pending sync, check `get_job_register_import` without `requisition_id`, `outcome` or `after`. While pending, recheck at intervals even if `nextCursor` is `null`. If still pending when you stop, return the receipt and put the status request alone in a fenced text block naming the workspace and import ID.

Do not automatically resubmit: another sync can repeat work. For an authorized new attempt, keep the original job register and scope (same `requisition_id` or whole register).

Once `status` is `complete` or `failed`, read from the first page of that final status. Filter by `requisition_id` or `outcome` for specific rows only; neither filter changes the original scope or status. Pass each `nextCursor` as `after` until it is `null`, keeping both filters unchanged. Report row outcomes separately from the overall status: a completed import can have failed rows, and a failed import can have saved jobs. Missing rows are reported, not removed.

Sync copies the mapped fields into MINDZ, and every synced job stays active. It does not edit the job register, analyze the JD, or start a match run. If analysis was requested, [prepare the job profile](../prepare-job-profile/SKILL.md) separately after that job succeeds. Otherwise offer to [check its requirements](../prepare-job-profile/SKILL.md) using the same Requisition ID. For a row needing attention, follow the receipt’s guidance instead.
