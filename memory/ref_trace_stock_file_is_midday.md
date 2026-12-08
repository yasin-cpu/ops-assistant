---
name: ref_trace_stock_file_is_midday
description: "GXO's stock file is cut MID-DAY, so a trace_batch_positions snapshot is not an end-of-day position — movement windows must be asymmetric"
metadata:
  type: reference
---

**GXO cuts the stock file partway through the day.** `trace_batch_positions` therefore holds a **mid-day** position. A PI count does not — a physical count IS an end-of-day truth. Treating both the same way silently loses or double-counts every movement GXO books after the file is cut.

The rule now in `trace_reconcile`:
- opening from `trace_baseline` → movements from `start + 1` (exclusive)
- opening from `trace_batch_positions` → movements from `start` (**inclusive**)
- closing on live `wms_stock` → movements to `p_to`/today
- closing on `trace_batch_positions` → movements to `end - 1` (**exclusive**)

**Proof — THRN-CTPNSF-GWP:** adjustment +3,000 dated 2026-06-24; the 24 Jun snapshot doesn't contain the SKU at all; it reads 3,000 in the 28 Jun snapshot and every one after; shipments start 22 Jul.

Impact: 90-day window **+28,493 → +4,424**, 30-day **+8,205 → +4,332**, PI→live unchanged at +3,341. Measured directly (a PI-anchored window ENDING on the 24 Jun snapshot): **−25,152 → −1,083**.

⚠ **The trap that hid this:** testing exclusive-vs-inclusive on *consecutive snapshot pairs* clears the old behaviour (exclusive won 4 of 6, once 3,969 vs 65,833) because both ends shift the same way and cancel. It only breaks when the two ends are **different kinds of source** — snapshot open, live close, i.e. every rolling window. Never validate a boundary rule on same-source pairs.

`WTHN-FF90 @ 2026-05-18` was this bug, mistaken for a one-row data error — see [[ref_trace_baseline_is_wms_position]]. Patches `2026-09-25a` (that row) and `2026-09-25b` (the general fix). Related: [[ref_trace_reconcile_window_snapping]], [[project_trace_dashboard]].
