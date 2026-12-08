---
name: ref-trace-baseline-is-wms-position
description: "trace_baseline holds the WMS POSITION at the count, not the counted result — so an absurd-looking baseline row paired with a dated adjustment is the balanced case, not a bug to hand-fix"
metadata: 
  node_type: memory
  type: reference
  originSessionId: feffe92a-112d-4dd8-b311-000478f5f067
  modified: 2026-09-10T13:11:21.848Z
---

In inbound-portal's Mass Balance (`/trace`), **`trace_baseline` is the WMS *position* at the baseline date, not the counted result.** A PI/cycle count on day *D* finds physical reality, but GXO books the deviation as a **dated adjustment on day *D+1* or later**. So the stockfile taken at *D* still carries the pre-correction position, and the correction arrives through the Adjustments input.

Therefore: **a baseline row that looks obviously wrong, paired with an adjustment that cancels it, is the BALANCED case.** Hand-fixing the baseline *and* letting the adjustment through subtracts the same correction twice.

⚠ Concretely: `trace_baseline` for **WTHN-FF90 @ 2026-05-17 must stay at 20,230,601** (the date 2023-06-01 mis-keyed as a quantity in GXO's system). GXO's own `-20,230,596` correction, dated 18 May, lives in `v_gxo_ledger_adjustments` (IA 694651481, reason 888). Reverse the baseline only together with excluding that adjustment — one without the other puts a 20.2M variance straight back on the page.

**The general lesson, worth more than the row:** a manual correction made while an automated feed did not exist becomes a double-count the moment that feed lands. The hand-fix down to 5 was *correct* in Aug 2026 and *wrong* by Sep 2026, with nothing in the code changing. When a feed goes live, audit the manual fixes it now duplicates.

Full write-up: `docs/trace-mass-balance-baseline.md`; the applied statement + reversal in `supabase/patches/2026-09-10e_trace_baseline_wthn_ff90_restore.sql`. Related: [[project-trace-dashboard]], [[ref-gxo-lot-batch-namespaces]].
