---
name: check-candidate-register
description: List, configure, preview or sync MINDZ candidate registers, choose a Drive account, check import history or locate rows with issues.
---

# Candidate registers

To list registers in the selected workspace, use `list_candidate_registers`, optionally filtered by `candidate_register_id`. Show the name, `candidateRegisterId` and inspection link (`url`) when available. For a complete list, follow `nextCursor` as `after` until null.

## Configure a register

Only when a workspace admin asks to save or change a register (`configureCandidateRegister`), call `configure_candidate_register` with `name`, the original Drive `url` (not the inspection link) and the full selection.

- **Create:** Omit `candidate_register_id`. Each save without an ID creates a separate register, even for the same file. If confirmation is lost, check the list and saved configuration before trying again.
- **Edit:** Pass the saved `candidate_register_id` and keep the same Drive file. Read `get_candidate_register_configuration` first: saving replaces the shared selection. Preserve unchanged settings, including the range and any tab selected by `gid`.

- For one worksheet, use `sheet_id` or the exact `sheet_name`. A native Sheets link’s `gid` also selects a tab.
- For all worksheets, omit both selectors and remove `gid` from both the query and fragment. If the scope is unclear, ask before saving.
- Use `range` only for Google Sheets, without a tab name. CSV needs no worksheet selection.

Return the saved `candidateRegisterId`. Saving does not check Drive access, read the file or import candidates.

## Preview or sync a register

Preview requires `configureCandidateRegister`. Sync and saving a personal account choice require `syncCandidateRegister`. Let MINDZ use the saved or sole account. If a choice is needed, call `list_drive_accounts` and ask which to use. Pass `drive_account_id` to the preview for this check only. Only with approval to save a choice for future register and CV reads, use `configure_candidate_register_account` with the saved `candidate_register_id` and `drive_account_id`.

- **Check only:** Call `preview_candidate_register` with the saved `candidate_register_id` or with the original `url` and proposed selection above, never both. This saves nothing. It checks the format and worksheet selection, not ranges, rows or CVs. Do not sync to check freshness.
- **Sync only on explicit request:** Confirm the intended register and worksheet scope if unclear. `start_candidate_register_sync` imports the saved selection, may download CVs and incur processing costs, and does not deactivate absent candidates or run matches. Keep the returned `importId`. If the result is uncertain, check history; do not resubmit. Refer uploads, forced reprocessing, cancellation and repairs to an operator.

## Check imports

- **Latest status:** Use `latestImport` from the register list. It may reflect an earlier worksheet selection. Null means no import is recorded.
- **Earlier attempts:** Use `list_candidate_register_imports` with the register’s `candidate_register_id`. Results are newest first. Follow `nextCursor` as `after` for more.
- **One attempt or a follow-up:** Pass the original `importId` as `import_id` to `get_candidate_register_import`. Do not substitute a newer import.

For “are our candidates up to date?”, show each register’s latest recorded attempt, its status and when it finished (or when it started if unfinished). A missing or failed attempt doesn’t establish the last successful import. Don’t claim the live source is unchanged.

Summarize row counts. Workbook totals cover only the recorded worksheets; note whether `rowTotalsFinal` is true. Unknown counts are not zero, and accepted rows are not a count of matchable candidates.

If a summary shows rows needing attention, offer to locate them in that import. Fetch the issue pages only when the user wants those details.

To locate problem rows, call `list_candidate_register_import_issues` with that exact `import_id`. Report the worksheet or row location, outcome, and guidance. For a complete list, pass `nextCursor` as `after` with the same import ID until the cursor is null, even after an empty worksheet. A skipped row, a rejected row, and an accepted row flagged for review are different outcomes.

Status and issue tools inspect past imports. They do not read the live candidate register, repair rows, or import candidates, and they are not prerequisites for a match.

For operator follow-up, give the import ID, the page’s snapshot ID, and the issue’s `issueIndex` together with its worksheet or row location. The issue index is not the sheet row number.
