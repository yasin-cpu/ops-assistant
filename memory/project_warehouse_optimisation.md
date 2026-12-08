---
name: project_warehouse_optimisation
description: Warehouse Optimisation — admin-only tab in the P&L module (/pnl/warehouse) measuring space use vs space paid for; batch-netted consolidation model
metadata: 
  node_type: memory
  type: project
  originSessionId: 2d528aa2-7a5c-4510-a7f4-1739dbc9eb93
  modified: 2026-09-23T00:00:00.000Z
---

Admin-only tab inside the P&L module of [[project_inbound_portal]], built 21 Aug 2026
and pushed direct to main. Full technical detail is in `CONTEXT.md` under
"Warehouse Optimisation — /pnl/warehouse"; this records only what the repo does
not make obvious.

**Origin.** Grew out of a question about how well the GXO warehouse is optimised.
Three analysis passes, each correcting the last — worth remembering because the
corrections are the interesting part:
1. Single stock-file snapshot → claimed 70% slot occupancy.
2. Six archived snapshots (files that happened to survive in `~/Downloads`,
   28 Jan – 21 Aug 2026) → capacity denominator was too small; occupancy is a
   **range, 55–76%**, not a point. Cube fill 17–21% held up and is the robust number.
3. Yasin pointed out the WMS cannot hold two batches in one location → forced a
   batch test that **withdrew the pick-face recommendation entirely** and
   re-pointed the whole prize at bulk.
4. Yasin spotted a reported "+£114k property step-up" was really a 4-week vs
   5-week reporting month. **No step-up existed; property is flat.**

**P&L CALENDAR TRAP — applies to any P&L work, not just this page.** The GXO
workbook runs a **5-4-4 calendar**: 12 reporting months over 52 weeks, so a month
is 4 *or* 5 weeks. Property and depreciation are fixed MONTHLY charges spread
across whatever weeks the month has, so the weekly figure swings 25% on a calendar
boundary with no cost change (Jun 5×£8,779 = Jul 4×£10,973 = £43,893). Therefore:
**annualise monthly ×12, never weekly ×52** (×52 overstated by £44k), and
**step-detect on monthly totals, never weekly**. Treatment is per-line — MHE lease
and security ARE genuine flat weeklies. Always check before assuming.

**The method that matters.** Any "fragmentation" measure must net off batch first:
`required = greatest(1, ceil(batch_cube / slot_cube))` per **(sku, batch)**, clamped
at zero per group. Measured result ~2.07 locations per batch — batch explains about
half the spread, and *least* where the spread is worst (9+ location SKUs are 77%
unexplained). Pick faces are correct and should be left alone; bulk holds ~6,900
avoidable positions (~£91k/yr).

**Standing asks of GXO** (both raised by this work, neither resolved):
- A **WMS location-master export**. Without it the rack grid is reconstructed from
  the location address convention and occupancy can only be a range. Highest-value
  single thing to obtain.
- Whether **one-batch-per-location is configured for bulk at all** — ~53% of bulk
  locations hold >1 batch vs ~6% of pick faces. This is a recall-traceability
  question before it is a space question.

**Own it going forward:** `wms_stock` is truncate-and-reload, so every figure is one
day. The six-snapshot history only existed by luck. Archiving the stock file on each
upload to `/api/wms-stock` would turn the trend into a live measure — not yet built.

**Peak forecast section** (added 23 Sep 2026, `wh_peak_forecast` RPC). Projects
where we land at Black Friday — cube on hand plus cube on order — against what we
actually held last year, aligned on **days-before-Black-Friday, not calendar date**.
Black Friday is derived (day after the 4th Thursday of November), so it self-maintains.
Three things that are not obvious from the code:

- **Compare on CBM, never units.** The two years come from different feeds — last
  year the emailed stock file backfilled into `trace_batch_positions`, this year
  `inventory_position`. Across the 13 days where both exist, cube agrees to **1.6%**
  but units differ by **−13.5%**; the gap is tiny-cube lines that move the count and
  not the space. The panel measures this live (`source_check`) rather than asserting it.
- **Only POs raised in the last N days count** (14 default, 7/21/30 switchable). The
  open-PO book is thousands of stale lines; the peak buy is a burst. Rolling, so it
  stays current as buying continues without anyone re-running anything.
- **`ly` must be the season slice.** `trace_batch_positions` also holds 2026 days, and
  18 May 2026 carries GXO's mis-keyed 20.2m-unit PI count — unsliced, that day IS
  "last year's peak". See [[ref_trace_baseline_is_wms_position]].

**Net of sales, added same day** after Yasin asked whether sell-through was in it. It
was not, and over a 65-day horizon that omission was the whole answer. Depletion =
trailing-28-day cube/day × **last year's own run-up uplift (1.206, measured against its
own trailing baseline at the same distance from the day)**. Validated by mass balance
over 30 Jul–21 Aug 2026: receipts 281.2 − sales 229.4 = **+51.8 predicted vs +52.0
actual, 0.4% out**. That reconciliation is what earns the right to subtract a sales rate
from a stock position — re-run it before trusting the model after any feed change.

At build time: 693 m³ on hand, 246 m³ on order (410 POs), expected sales 735 m³ →
**net 205 m³ at Black Friday vs last year's peak of 841 m³**. The actionable number is
**882 m³ of intake needed to match last year, 246 raised, ~637 m³ still to place**.
Gross (939 m³, +11.6%) is kept only for the bridge — never quote it. SKU breadth stays
gross and is labelled so: you do not lose a SKU by selling some of it.

**Known gap:** the 2025 backfill starts 1 Oct 2025 = T-58 before Black Friday, so the
"last year, same point" column is blank until this year reaches T-58. The mailbox holds
stock files back to **17 Sep 2025** (T-72); re-running the backfill workflow with
START = 2025-09-17 closes it. See [[project_trace_dashboard]].

Related: [[project_pnl_module]], [[project_trace_dashboard]] (same `lot` = LPN vs
`batch` = supplier-batch trap), [[project_inbound_portal]].
