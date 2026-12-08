---
name: ref_trace_reconcile_window_snapping
description: "trace_reconcile's opening position must be snapped via trace_start_asof, and movement windows must run from the snapped date or the gap becomes phantom variance"
metadata: 
  node_type: memory
  type: reference
  originSessionId: 74406a2a-7241-4c80-a1a5-59c15c3cbd4c
  modified: 2026-09-18T15:31:22.006Z
---

`trace_reconcile` can now open from any date, not just the PI count. Two things must hold, and both are easy to get wrong:

1. **Opening position must be snapped.** It used to read `trace_baseline where baseline_date = p_from` — an exact match on the one PI count (2026-05-17). Any other date returned no rows, so Start would be 0 and every variance would equal actual ending. `trace_start_asof(p_from)` resolves it: exact PI count if one exists (audited, 24,120 rows), else latest `trace_batch_positions` snapshot (~11k rows), else NULL if the date precedes all coverage.

2. **Every movement window must run from the SNAPPED date, not the requested one.** Snapshots are sparse — 2026-07-20 snaps back to 2026-07-07, 13 days. Opening from the 7 Jul position while counting receipts/shipments from 20 Jul drops 13 days of movement and reports the gap as variance.

`trace_batch_positions` is sound as an opening source: 11,409 rows / 935,573 units on 21 Aug against 10,757 / 909,157 live. Coverage is irregular and ended 2026-08-21 as of 2026-09-18.

**Regression check that matters:** the 17 May default must stay byte-identical. Prove it by diffing the function against an inline copy of the old logic *in one transaction* — live wms_stock/shipments ingest hourly, so comparing across minutes shows fake drift (got 24,952 rows each side, 0 differing).

NULL from `trace_start_asof` returns zero rows, which reads as "no variance" — callers must surface it explicitly. See [[ref_trace_batch_rekey_variance]], [[project_trace_dashboard]].
