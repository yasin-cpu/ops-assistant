---
name: ref-gxo-lpn-encodes-receipt-date
description: "A GXO licence plate encodes the date it was created — L + YY + DDD (day of year) + serial; verified 132,543/132,544 exact against trace_inbound"
metadata: 
  node_type: memory
  type: reference
  originSessionId: 4a770660-2099-4601-88f7-da3685a35958
  modified: 2026-09-14T09:38:06.995Z
---

A GXO licence plate (LPN) encodes the date it was created:
**`L` + `YY` + `DDD` + serial**, where `DDD` is the day of the year.

- `L26215066718` → 2026 day 215 → **3 Aug 2026**
- `L26247629996` → 2026 day 247 → **4 Sep 2026**
- `L26250664864` → 2026 day 250 → **7 Sep 2026**

SQL to decode:

```sql
date '2025-12-31' + (substring(lot from 4 for 3))::int
  + ((substring(lot from 2 for 2))::int - 26) * 365
```

**Verified 14 Sep 2026** against every `trace_inbound` row carrying both a plate
and a real `received_date`: **132,543 of 132,544 exact**, one row off by a single
day. Offsets ranged only -1..0.

**What it actually dates.** The date the *plate* was created, which equals the
receipt date only for a receipt-time plate. GXO re-plate on putaway and replen
(see [[ref-gxo-lot-batch-namespaces]]), so a plate on a shelf today may encode
the re-plate date, not the original goods receipt. Corroborate before relying on
it: a brand-new supplier batch alongside the plate means a genuine receipt; an
already-known batch on a new plate is more likely a re-plate.

**Why this matters.** It is often the *only* way to date an arrival. Plates from
the short-dated-bulk-watch Slack alert are shelf plates, and roughly 4 in 10 of
those never reach `trace_inbound` at all (58% of a 2,000-row `wms_stock` sample
were findable by plate, 71% by supplier batch). The decode works on any plate,
including stock that arrived after a feed stalled.

Related: [[project-trace-dashboard]], [[ref-gxo-lot-batch-namespaces]].
