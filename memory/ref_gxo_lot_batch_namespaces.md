---
name: ref-gxo-lot-batch-namespaces
description: "GXO's `lot` is an LPN at receipt but a supplier batch on outbound; the Snowflake stock-on-hand report is the only place both appear together — and keying analysis on the wrong one silently shrinks coverage rather than erroring"
metadata: 
  node_type: memory
  type: reference
  originSessionId: b0215fb8-4502-46bb-8846-f117756a4808
  modified: 2026-09-08T10:52:03.522Z
---

GXO's `lot` field carries **two different namespaces** depending on where you
read it: a **GXO LPN** (`L` + 11 digits — a pallet licence plate) at receipt, and
a **supplier batch** on outbound (`shipment_lots.lot`). They must never be joined
directly — doing so manufactures a key that can never match, producing phantom
rows and fake variance.

Measured 8 Sep 2026: **80% of distinct `wms_stock` (sku, lot) pairs are
LPN-shaped**, while **only 1 of 7,865** 30-day `shipment_lots` pairs is. On the
Snowflake report, 83% of distinct `LOT` values are LPNs and `BATCH` is *never*
one.

`HEALF.HEALF_BI.STOCK_ON_HAND_WITH_LOT_EXPIRY_GXO_REPORT` (Snowflake, wired via
`lib/snowflake.ts`) carries `LOT` and `BATCH` as **separate columns on the same
row** — the only place the two namespaces meet. Synced two ways: into
`gxo_lot_batch_map` by `/api/cron/lot-batch-map`, and into `gxo_stock_snapshots`
(daily point-in-time stock by **batch**) by `/api/cron/stock-snapshots`. Full
detail: `docs/gxo-lot-batch-bridge.md`.

**Why:** this was the single blocker on batch-level traceability for
[[project-trace-dashboard]], and it silently degrades any batch join that ignores
it. The FEFO detector ([[project-fefo-snapshot-proof]]) is the cautionary tale —
v2 resolved expiry from `wms_stock.lot` and compared against
`shipment_lots.lot`, so it could only ever judge the sliver where the two
namespaces coincided: 13,590 evaluable orders out of ~111k. It didn't error or
look broken; it just quietly measured a fifth of the estate and read as
complete.

**How to apply:** for anything comparing against outbound, key on **batch**
(`coalesce(nullif(batch,''), lot)` on the report). Expect a wrong-namespace key
to fail as *narrowed coverage*, never as an error — so always sanity-check how
many rows an analysis actually evaluated against how many exist. The Snowflake
snapshot only starts **2026-07-06** while receipt history goes back to 2 Jan, so
resolution is structurally partial — ~83% inside the window, ~13% before it,
decaying the further back you go. An unresolved batch means **UNKNOWN, not
absent**; never count unresolved rows as "no batch". The report covers two pools
— Healf Good Stock and Healf **Bad** Stock (BAZ/RETOUR, not pickable) — which
must never be summed; `trace_reconcile` filters to Good Stock only.

## Resolving LPN → batch in Postgres

`gxo_lot_batch_map` (sku, lot, batch, candidate_count) is the local bridge — 93,996 rows, synced from Snowflake by `/api/cron/lot-batch-map`, never truncated. **Only trust `candidate_count = 1`**, the rule `v_gxo_ledger_adjustments` already applies.

`(sku, lot) → batch` is unique across every source checked (0 multi-batch pairs in 28,158 wms_stock / 701 COPACK / 93,996 map), so one batch column per row is safe.

Used to fix the COPACK tracking (see [[ref_gxo_ledger_iq_transactions]]): `relab_copack_history.batch`/`batch_source` and the `v_relab_qc_relabelled_batches` view. Prefer a **view** when resolving through this map — it grows daily, so stored resolutions go stale while a view self-heals.
