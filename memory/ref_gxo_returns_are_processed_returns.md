---
name: ref_gxo_returns_are_processed_returns
description: "GXO's returns report = returns PROCESSED; good stock goes back via an inventory adjustment, so crediting the returns feed to calc_end double-counts"
metadata:
  type: reference
---

**"Healf Returns Yesterday by Line" reports what GXO has PROCESSED, not goods awaiting disposition.** Yasin, 25 Sep 2026: *"it's only what they have processed, if its good stock it would be adjusted on."*

So a processed return that is good stock is put back into Good Stock by an **inventory adjustment** — which already reaches `/trace` through `v_gxo_ledger_adjustments`. `trace_reconcile` used to ALSO add the returns feed to `calc_end`, counting the same physical unit twice and reporting stock as missing that was never missing. Removed in patch `2026-09-25b`; `returned_units` now always 0 so rows still foot.

Estate, since the 2026-05-17 PI count, SKU grain, POSM+samples excluded: **−14,577 → +3,341**, with +17,918 of returns taken out of `calc_end`.

The confirming check: if 17,918 units had genuinely re-entered stock there would be a pool somewhere. Return-related ledger reasons over the window total **594 units** (772 +417, 797 +191, 789 −14) and the whole of Healf Bad Stock is **1,375**. Nothing like 17,918 exists — because it arrives as ordinary adjustments.

**Do NOT exclude GWP SKUs as if they were samples.** GWP is picked and shipped as a normal outbound line (38 SKUs, 21,896 units shipped vs 9,883 adjusted on since the PI count). Their large positive adjustments are multipack **breakdowns** — a 12-pack booked down, 12 singles booked up. Related: [[ref_trace_stock_file_is_midday]], [[project_trace_dashboard]].
