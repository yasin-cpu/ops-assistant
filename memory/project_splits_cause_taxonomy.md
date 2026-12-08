---
name: project-splits-cause-taxonomy
description: /pipeline Splits tab rebuilt 28 Aug 2026 around pipeline_split_causes — cause-based buckets replacing the loose/strict classifiers
metadata: 
  node_type: memory
  type: project
  originSessionId: f9c4858a-e86d-4878-98b2-280d2557b544
  modified: 2026-08-28T14:47:48.159Z
---

The `/pipeline` Splits tab was rebuilt on **28 Aug 2026** around a single causal
classifier, `public.pipeline_split_causes(lookback_days, stuck_days)`, replacing
two divergent ones (`pipeline_order_classifications` for Sections A/D,
`pipeline_strict_order_classifications` for Section C — a May bed-in that never
completed).

Primary buckets, in priority order — `not_split`, `stuck`, `pending`,
`physically_required`, `backorder_split`, `samples_only_split`,
`processor_split_delayed`, `processor_split_same_day`, `gxo_pack_split` —
ordered unavoidable → upstream → GXO, so the bucket names who to act on. Each
order also carries a `reasons` jsonb array of **every** contributing factor
(Yasin's ask: "I want to know all reasons for splits"), so an order that is both
over-cap and backordered says so rather than collapsing to one bucket.

Only `gxo_pack_split` is billable to GXO — Section C's cost model was repointed
onto it (30-day: 80 orders / 83 extra parcels, vs the 326 upstream splits it
was previously charging for). See [[ref-pipeline-split-origin]] for why.

Three physical-fit corrections (the last added 28 Aug after a yoga-mat
false positive, `#H-2739775`):
- Window off-by-one: `>= current_date - N` spans N+1 days; now `- (N - 1)`.
- Parcel-fit now matches `lib/dims/splitShipment.ts` — cube × 1.4 packing factor
  against BOX-5 (91,521 cm³) — not raw cube against the 96,000 cm³ envelope.
  The SQL and TS halves previously disagreed on whether an order fits.
- **Single-item dimension test** (`2026-08-28_split_causes_item_dims.sql`): an
  item whose sorted dims exceed BOX-5's 59.4 × 39.4 × 39.1 cm fits no box, so
  the order is `physically_required` however small its cube. A 66.5 cm yoga mat
  (7.3 L) was being billed to GXO as a pack split. `splitShipment.ts` always had
  this rule (`item_too_big`); the SQL side didn't.
- **Ships-in-supplier-carton** (`2026-08-28_split_causes_standalone_skus.sql`):
  some items (Wonder Ovens, juicers, blenders, cold plunge) fit BOX-5 on every
  axis and under the cube cap but are never re-boxed. Derived, not flagged:
  `sku_ship_profile.ships_standalone` = ≥95% of the SKU's containers held only
  that SKU, over ≥10 containers, cube ≥20 L, trailing 90d. **The cube floor is a
  circularity guard** — "GXO always ships it alone so it's not GXO's fault" is
  self-confirming, so behavioural evidence only counts for items bulky enough
  for it to be physical; 11 small always-alone SKUs correctly stay GXO faults.
  Rebuilt by `refresh_sku_ship_profile()` from the same cron, before the
  snapshot. Review that table as it grows — it is the list of SKUs the tab
  declines to bill GXO for.

`item_dims.oversized_for_standard_parcel` is **populated and load-bearing** —
400 SKUs, 142 with a dimension over 60 cm, and 327 of 471 single-request
multi-box orders carry one — despite the May migration landing it "dormant".
Treat it as real operator data. But it is hand-maintained and can be NULL (not
false) for a SKU that genuinely won't fit, so it must never be the only physical
guard; that is what the derived dimension test above is for.

Perf: `pipeline_split_cause_snapshot` + `pipeline_split_causes_cached`, refreshed
by `refresh_pipeline_split_classifications` (cron, every 30 min). 186ms across
three windows vs ~18s live. Cohort key is pipeline + item_dims + today's date —
deliberately **not** wms_stock, since the causal classifier never reads WMS stock.

**Fulfilment timestamps.** The expander shows a timeline from two sources, kept
apart because they differ in kind. `shopify_fulfillments` gives REAL event times
(second resolution, one row per parcel `#H-xxxx-F1/-F2` with tracking); the API
route fetches it beside the RPC so a gap in that sync degrades the panel rather
than breaking classification. Everything from the GXO pipeline feed
(`first_seen_at`/`first_picked_at`/`first_shipped_at`) is UPLOAD-stamped, ~hourly
— 55.8% land within 2 min of the top of an hour across only 67 distinct hours in
7 days — so ordering is reliable but sub-hour gaps are not durations.
**`fulfillment_requested_at` is NULL on all 562,826 rows**, so the "GXO Order
Processor requested fulfillment" event time is NOT available; it lives on the
GraphQL fulfillmentOrder, not the REST fulfillment object. See
[[ref-pipeline-split-origin]].

Shopify times independently corroborate the taxonomy on a signal the classifier
never uses — median gap between an order's fulfilments: gxo_pack_split 1s,
physically_required 1s, processor_split_same_day 1.8h, processor_split_delayed
4.0d, backorder_split 7.9d.

**Inferred out-of-stock** (`2026-09-19_split_causes_inferred_oos.sql`, raised on
`#H-2824176`): a processor raising a 2nd fulfilment request days later is
reacting to STOCK, not splitting by choice — and `first_backorder_at` never
catches it, because when GXO just creates the later order no line is ever seen
in BACKORDER. Now tests the late request's SKUs against `gxo_stock_snapshots` as
at the first request. **Folded into the existing `backorder_split` bucket, NOT a
new one** — one cause, one bucket; `reasons` carries the evidence (`backorder`
explicit vs `late_sku_out_of_stock` inferred, 218 orders have both). Yasin
pushed back on a separate bucket and was right.
Missing-day guard: the stock file misses days (12 of 75 Jul–Sep), so each
first-request date resolves to the most recent snapshot within 3 days; no
snapshot = untestable, never "no stock" (that guard moved 77 orders).
30-day effect: backorder_split 342→1,364, processor_split_delayed 1,688→670 —
the residual 670 had stock all along and are the real processor issue.
Probe scoped to orders with requests spanning >1 date (~1.7k of ~123k) or the
refresh times out. Tile relabelled "Out of stock".

Patch: `supabase/patches/2026-08-28_split_causes.sql`. Applied to prod and
pushed to main (`4d2c65d`, `ac56229`, `eb023a6`, `451a79a`, `48c83c4`).
30-day buckets after all three: processor 1,509 · physically_required 430 ·
backorder 179 · gxo_pack_split 80 · pending 37 · samples-only 16. The page is auth-gated, so the rendered UI was never
visually verified — only the RPCs, tsc and `next build`.

**Absent = zero (28 Oct 2026, `2026-10-28_split_causes_absent_sku_is_zero.sql`, raised on `#H-2970420`).** `inventory_daily_pfs` (netted feed) has had no rows since 18 Sep 2026, so everything falls to the GXO stock file — and the fallback read "SKU has no row" as unknown, because the stock file only lists SKUs with stock. Fix resolves the file date per request date and counts absence as 0, guarded to SKUs the file carried in the prior 120 days. 30-day effect: processor_split 1,313 → 624, backorder_split 619 → 1,309, stock_not_checked 654 → 69; physically_required / gxo_pack_split unchanged. Expander probe got the same fallback (it had only read the dead feed). Netted feed death is still unalerted.

**Pre-order flag + long windows (28 Oct 2026).** A late line sold with Shopify `_oos: true` / `_preorder_date` counts as a stock split whatever the stock file says (reason `late_sku_preorder`; raised on `#H-2983178`, where 3 committed units sat in the file). Flags come from `lineItems.customAttributes` via `capture_shopify_line_flags()` into `shopify_order_line_flags`, which keeps history past the 60-day refill. 30-day processor_split 1,313 → 636 → 233. 90/180-day windows are copied daily from `pipeline_split_cause_archive` (each order's latest 30-day result) by `/api/cron/refresh-pipeline-splits-long` — the live classifier can't run past 30 days within PostgREST's 30s. The 180-day processor figure is an upper bound: no stock file before 6 Jul, no Shopify flags past 60 days.

**28 Oct 2026 rule changes (patches 28j, 28l; history re-labelled via `pipeline_split_reclassify_chunk`):**
- Request on a separate day ⇒ `backorder_split` (Yasin: the processor only defers a line it couldn't allocate). Netted-era evidence 67/70 short. Tag `separate_day_assumed_oos` when there's no stock proof. Requests before the lookback window now count (`earlier_request_before_window`).
- Later request first seen within 2h after the processor's stock syncs (**13:30 and 22:30 UK**) ⇒ `backorder_split`, tag `released_after_stock_sync`. first_seen_at is the ~hourly upload, hence 2h.
- What's left as `processor_split` = same-day, outside the sync windows (incl. both requests in the same upload). 30d: 644 → 118; 180d: 7,431 → 644.
- Physical stock file can't see commitments, so "stock looked fine" from it is not evidence of a processor fault. Shopify line `_oos` flags (shopify_order_line_flags) were still empty on 28 Oct.

**Netted feed restored (28 Oct 2026).** `inventory_daily_pfs` was never "dead" — it was a one-off manual load (19 Sep) never scheduled. Now `/api/cron/sync-inventory-daily-pfs` (08:40, trailing 7d) + watchdog `inventory-daily-pfs` (60h). Backfilled 28 Apr–27 Oct. **`INV_QTY_PFS` is already sellable, net of committed** (IS_OOS_PFS ⇔ INV_QTY_PFS ≤ 0, 317,574 Oct rows, 0 exceptions); `net_available` was `inv − committed` (double-netting, 6,048 false-short SKU-days) — patch 28j made it `inv_qty`. After: 30d processor_split 118, stock_held_copack 26, stock_not_checked 0; 90d 300; 180d 644.
- **Sync timing uses Shopify's exact push time (patch 28m)**, not pipeline.first_seen_at (the hourly upload runs 1-3h late: #H-2992168 pushed 14:40, first seen 16:00). Source: Shopify timeline event "GXO Order Processor requested fulfillment of N items", harvested into `shopify_fulfillment_requests` by `/api/cron/sync-fulfillment-requests` (every 15 min, multi-request orders, 60-day Shopify horizon). Window 90 min after 13:30/22:30; upload-time 2h rule only as fallback. 30d processor_split 118 → 58.
