---
name: project-fefo-snapshot-proof
description: "FEFO exceptions on /stock-anomalies judge the REPLEN decision (bulk → pick face), not the pick — GXO apply FEFO at replenishment; proved against their own daily stock file and read per stranded batch"
metadata: 
  node_type: memory
  type: project
  originSessionId: b0215fb8-4502-46bb-8846-f117756a4808
  modified: 2026-09-08T10:52:20.370Z
---

FEFO v3 (shipped 8 Sep 2026, `supabase/patches/2026-09-08_fefo_v3_snapshot_proof.sql`)
stopped *inferring* that a shorter-dated batch was on the shelf at pick time. It
reads **GXO's own daily stock file** — Snowflake
`STOCK_ON_HAND_WITH_LOT_EXPIRY_GXO_REPORT`, synced to `gxo_stock_snapshots`,
from 2026-07-06 — for the snapshot on/just before the ship date and requires
pickable Good Stock, with the quantity attached. Grades: `snapshot_spanning`
(present either side of the pick), `snapshot_before`, `bracket_only` (pre-July,
v2 inference). A candidate showing zero pickable stock is `cleared` — GXO
exonerated, and the count is reported.

Run 13: 112,264 FEFO-relevant ship events, 67,573 breaches, **1,428 SKUs /
2,052 stranded batches**, 74,246 units recoverable, 48,040 cleared, 67.8% of
orders where a choice existed (v2 said 64.08% on a 14× narrower base — a useful
cross-check). See [[ref-gxo-lot-batch-namespaces]] for why the base widened.

**GXO APPLY FEFO AT REPLENISHMENT, NOT AT PICKING** (Yasin, 8 Sep 2026). A
picker takes whatever is in the pick face, so a longer-dated batch shipping is
not a picker decision about expiry. v4 therefore judges the replen: when a batch
was moved from bulk into a pick face, was a shorter-dated batch of the same SKU
sitting in **bulk** — replenishable — on GXO's stock file that day? Replens are
detected by walking each `(sku, batch)` across consecutive daily files: a rise in
`qty_pick` is stock arriving, a matching fall in `qty_bulk` corroborates the
source (`replen_from_bulk`), otherwise `pick_increase`.

Run 14 (60d, >=30d gap): 21,985 replens, 11,319 judgeable, **6,998 breached =
61.8%**, 1,324 SKUs, **1,972 stranded batches**, 93,077 units passed over. Close
to v3's ship-level 67.8% and v2's 64% — three event models, same magnitude.

The ship-level rate survives only as the **downstream effect** (what customers
received). Never quote it at GXO as a pick failure: they will correctly answer
that bulk is not pickable.

**Why:** the numbers are GXO-facing, so the standard is proof rather than
plausibility — and the export is the artefact that goes to them.

**How to apply:**
- **Read the rate per (sku, batch), never per event.** One batch left in bulk
  breaches again on every later replen — HTAB-UNFL's P25227004A sat at bulk 300 /
  pick 0 for every day of coverage. `units_passed_over` is capped per batch by
  its own quantity for the same reason; `fefo_stranded_batches()` is the worklist.
- **Two guards, both load-bearing:** a candidate must have had BULK stock (a
  batch sitting only in a pick face could not have been replenished instead), and
  must still have been in date on the day — otherwise the detector accuses GXO of
  failing to bring forward dead stock. Counts are a FLOOR: a batch replenished
  and picked down inside one day shows no net rise and is invisible.
- **Never overload an RPC the app calls.** Adding a third arg to `fefo_refresh`
  left both signatures resolvable; PostgREST refuses to choose and every call
  400s until the old signature is dropped.
- **Never hand-retry the refresh.** It takes ~85–125s while Supabase's HTTP
  gateway cuts at 60s, so the caller always sees a failure on a job that
  succeeded. `/api/cron/fefo-refresh` fires, expects the hang-up, and polls
  `fefo_runs` for the completion stamp; a row with null `elapsed_ms` IS the
  in-flight marker. Concurrent refreshes starve each other (three took minutes
  each).
- **A denominator bug looks like a finding.** Two intermediate runs reported
  100% and 93% purely from how "a FEFO choice existed" was counted. Relevance
  must be gap-agnostic AND direction-agnostic: if the only alternative was
  longer-dated, shipping this one WAS correct FEFO and counts as compliant.
- Reads `fefo_exceptions` / `fefo_runs` from the nightly `fefo_refresh()`, so
  the headline, SKU list and order evidence always come from one run.
