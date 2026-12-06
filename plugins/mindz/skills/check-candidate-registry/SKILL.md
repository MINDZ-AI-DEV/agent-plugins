---
name: check-candidate-registry
description: Check a MINDZ candidate registry import, summarize its recorded row counts, or locate worksheet rows with import issues.
---

# Check a candidate registry import

Use `get_candidate_pool_status` in the selected workspace. Pass `source_id` for a known registry or `import_id` for a specific import. Otherwise the response shows the latest recorded import per source. Keep its `importId` for follow-up questions so a newer import does not change the answer.

Describe the recorded status and row counts. Workbook totals cover only the recorded worksheets; note whether `rowTotalsFinal` is true. Unknown counts are not zero, and accepted rows are not a count of matchable candidates.

To locate problem rows, call `list_candidate_pool_issues` with that exact `import_id`. Report the worksheet or row location, outcome, and guidance. For a complete list, pass the fields of `nextCursor` (`snapshot_id` and, when present, `after`) with the same import ID until the cursor is null, even after an empty worksheet. A skipped row, a rejected row, and an accepted row flagged for review are different outcomes.

These tools inspect past imports. They do not read the live registry, repair rows, or import candidates, and they are not prerequisites for a match.

For operator follow-up, give the import ID, the page’s snapshot ID, and the issue’s `issueIndex` together with its worksheet or row location. The issue index is not the sheet row number.
