---
name: ref_trace_batch_rekey_variance
description: "Most /trace batch-level variance is batch re-keying, not stock loss — receipts arrive unbatched and are batched later, which is not an adjustment"
metadata: 
  node_type: memory
  type: reference
  originSessionId: 74406a2a-7241-4c80-a1a5-59c15c3cbd4c
  modified: 2026-09-18T15:31:12.148Z
---

On /trace, **batch-level variance mostly measures batch ATTRIBUTION quality, not stock integrity.** Stock is received with no batch and a batch is assigned later; a re-key is not a stock movement, so no adjustment row exists for it. It lands as a negative on the blank batch and a matching positive on the real one.

Measured from the 2026-05-17 PI count:
- blank-batch rows net **−339,350** of the −390,986 total negative
- |variance| per batch **565,391** → per SKU **300,525**, so **264,866 units (47%) cancels inside SKUs**
- positive variance per batch **174,405** → per SKU **41,972** (76% was attribution)
- receipts arrive **43% unbatched** (737,361 blank vs 977,756 batched); shipments leave only **22% unbatched** — units enter the blank bucket and leave from a batched one

**Net variance is identical at either grouping** — that invariant is how to check a grouping change is sound. Use `trace_reconcile(..., p_group => 'sku')` for the stock question, `'batch'` for attribution.

Consequence: any finding measured per `(sku, batch)` is inflated by this. The unreceipted-arrivals shortfall looked like 20% of positive variance at batch level but is **9%** by SKU — and that finding was itself superseded: the stock *was* receipted, in the ledger's IQ stream. See [[ref_gxo_ledger_iq_transactions]]. THRN-C does survive the collapse (+5,400 by SKU), but the cause is our feed, not the warehouse: the ledger has all 8 pallets.

Also: the PI anchor is one ever-lengthening window, so it shows four months of accumulated drift. Last 30 days nets **+8,042 on 926,895 opening units (0.87%)**. See [[ref_trace_reconcile_window_snapping]], [[project_trace_dashboard]], [[ref_trace_baseline_is_wms_position]].
