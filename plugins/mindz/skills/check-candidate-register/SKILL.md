---
name: check-candidate-register
description: Check how up to date MINDZ candidate imports are, list candidate registers, summarize current or earlier imports, or locate worksheet rows with issues.
---

# Check a candidate register import

In the selected workspace, choose the read that answers the question:

- **Registers or latest status:** Use `list_candidate_registers`, optionally filtered by `candidate_register_id`. Each register has a `latestImport`, or null if none is recorded.
- **Earlier attempts:** Use `list_candidate_register_imports` with the register’s `candidate_register_id`. Results are newest first. For either list, pass `nextCursor` as `after` until null when a complete list is needed.
- **One attempt or a follow-up:** Pass the original `importId` as `import_id` to `get_candidate_register_import`. Do not substitute a newer import.

For “are our candidates up to date?”, show each register’s latest recorded attempt, its status and when it finished (or when it started if unfinished). A missing or failed attempt doesn’t establish the last successful import. Don’t claim the live source is unchanged.

Summarize row counts. Workbook totals cover only the recorded worksheets; note whether `rowTotalsFinal` is true. Unknown counts are not zero, and accepted rows are not a count of matchable candidates.

If a summary shows rows needing attention, offer to locate them in that import. Fetch the issue pages only when the user wants those details.

To locate problem rows, call `list_candidate_register_import_issues` with that exact `import_id`. Report the worksheet or row location, outcome, and guidance. For a complete list, pass `nextCursor` as `after` with the same import ID until the cursor is null, even after an empty worksheet. A skipped row, a rejected row, and an accepted row flagged for review are different outcomes.

These tools inspect past imports. They do not read the live candidate register, repair rows, or import candidates, and they are not prerequisites for a match.

For operator follow-up, give the import ID, the page’s snapshot ID, and the issue’s `issueIndex` together with its worksheet or row location. The issue index is not the sheet row number.
