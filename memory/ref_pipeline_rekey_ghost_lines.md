---
name: ref-pipeline-rekey-ghost-lines
description: pipeline open lines are mostly ghosts — GXO re-keys New Line Number on every re-plan and the portal upserts each one as a new permanent row
metadata:
  type: reference
---

`pipeline.line_number` comes from GXO's **New Line Number**, which GXO rewrites every
time it re-plans a line (`3` → `3.001` → `3.004` → … → `3.01` ships). The portal's upsert
key is `(client_order_number, sku, line_number)`, so **every re-plan creates a new
permanent row**. Only the final key ever reaches SHIPPED; all the earlier keys drop out of
the daily file and freeze at their last status (usually IN WMS / IN OMS) forever.

Scale, measured 10 Nov 2026: 113,772 lines across all snapshots are not SHIPPED. 103,892
of those were last carried by a GXO file before 9 Nov, i.e. frozen. Of the 42,447 frozen
lines with `order_date >= 1 Jun 2026` (where `shipment_lots` is complete), **42,343 —
99.8% — had in fact shipped**. Only **104** were genuinely unresolved.

Worked example `#H-3017247` / BL-BPB-NW: Shopify ordered 20. pipeline carries nine IN WMS
rows (`1`, `1.001`–`1.008`) totalling 110 ghost units, plus `1.01` ×10 and `1.011` ×10
SHIPPED = the real 20.

**How to apply.**
- Never sum `qty_ordered` over open pipeline lines — it multiplies demand several-fold.
- To judge whether a line really shipped, join `(client_order_number, sku)` to
  `shipment_lots` (GXO's own dispatch history, complete from 18 May 2026), not to the
  sibling line number.
- A line last seen in a file more than a day or two ago cannot still be in progress — the
  only genuinely open lines are the ones in the most recent upload.
- Latest-snapshot mode hides this; it bites on all-time / widened searches (the Pipeline
  search cascade widens to all-time when the latest cohort is empty).

Related: [[ref-pipeline-split-origin]] (gxo_order_number = fulfilment request),
[[ref-pipeline-missing-unsent-lines]] (the opposite gap — lines never pushed at all),
[[ref-shopify-unfulfilled-quantity-trap]].
