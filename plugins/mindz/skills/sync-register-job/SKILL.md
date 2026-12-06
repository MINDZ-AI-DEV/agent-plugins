---
name: sync-register-job
description: Find or inspect a job in a live MINDZ source Register, including a job not yet imported, or sync one selected row into the workspace.
---

# Find or sync a Register job

Work in the selected workspace. Use the specified Register ID, or reuse the saved job’s `sourceId` from `get_requisition`. Only use `list_registers` if the Register is unknown. If several could be the intended source, resolve that choice before syncing.

Search the live source with `list_register_requisitions` and `q` when needed. For a known Requisition ID, go straight to `inspect_register_requisition` with that ID and `source_id`. Explain what the row would do (including closing the imported job) using the returned state and detail. A request to find, inspect, or preview a row ends here.

When the recruiter requests a sync and inspection says the row is ready, call `sync_register_requisition` with the same Register and exact Requisition ID and a fresh UUID as `sync_id`. Keep that ID. If pending or the response is lost, check `get_register_sync` with the same Register and sync ID. Report the actual row outcome: a completed scan alone does not mean the job was updated.

Sync copies the mapped fields and status into MINDZ; it does not edit the source, analyze the JD, or run a match. Follow the receipt’s guidance if the row needs attention.
