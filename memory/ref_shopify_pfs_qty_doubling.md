---
name: ref-shopify-pfs-qty-doubling
description: shopify_stock.inventory_qty_pfs can be an inflated multiple of true stock; cross-check against inventory_qty_locations
metadata: 
  node_type: memory
  type: reference
  originSessionId: 54107216-31d8-4d77-b067-1e9ffbd15272
---

In inbound-portal, `shopify_stock.inventory_qty_pfs` (the "SHOPIFY QTY" column on `/stock`) is computed by `swap_shopify_stock_from_staging()` as `sum(available)` over `shopify_inventory_levels_staging`. That table has **no unique constraint on (inventory_item_id, location_id)** — only a synthetic `id` PK — so any replayed range of the levels walk double-counts.

**Cross-check field:** `inventory_qty_locations` in the same row is built with `jsonb_object_agg`, which silently collapses duplicate keys instead of adding them, so it is NOT inflated. Caveat (Codex review): the aggregate has no `ORDER BY`, so on duplicate keys it keeps an *arbitrary* one of the duplicate rows, not provably the newest. It's a reliable inflation *detector*, not a guaranteed source of truth — in practice the replayed rows carry identical values so it reads correct. Comparing the two is the fastest integrity test:

```sql
select sku, inventory_qty_pfs,
       (select sum(v::int) from jsonb_each_text(inventory_qty_locations) e(k,v)
        where k = '81929470191') as true_pfs
from shopify_stock where inventory_qty_locations is not null;
```
(`81929470191` = the PFS fulfilment location; `inventory_qty_all` is Shopify's all-location aggregate and also matches Shopify Admin closely.)

**Why:** the levels phase resumes from an integer offset cursor in `shopify_sync_state`. If a tick inserts staging rows but is killed before persisting the advanced offset (45s fetch budget + swap inside a 60s `maxDuration`), the next tick replays that range and appends. Staging is only truncated when `cursor is null AND phase = 'products'`, so a mid-levels replay never clears it. Same bug class as the documented 17 May 2026 9x products-staging duplication.

**Diagnostic signature:** inflated SKUs form a *contiguous interval* when ordered by `inventory_item_id` (the walk's sort key) — clean head, doubled middle, and usually a short clean tail (the range the dying pass never reached). Observed 18 Aug 2026: doubled interval ≈ items 3,307–7,919 of 7,960; 4,460 SKUs at exactly 2x (261k phantom units) vs 3,500 clean. A clean tail means the first pass died *mid-loop*, not at the swap.

**How to apply:** never trust a large negative VARIANCE on `/stock` without checking `inventory_qty_pfs` against `inventory_qty_locations` first — the WMS side is usually right. But only rows showing the duplicate signature are false positives; don't dismiss all variances.

**FIXED 18 Aug 2026** (commits 38abb7e + aa7dd1d, main). Migration applied live before the code deploy — deploy order matters, the `onConflict` upsert fails without the unique index. Verified: 13,061 SKUs checked, 0 mismatched; 17,046 staging rows = 17,046 distinct pairs.

**The inflation was INTERMITTENT, not persistent** — it appeared and disappeared per cycle depending on whether a replay happened. Consequence: `shopify_adjustment_watch` fired a wave of false "unexplained drop" flags each time a clean cycle deflated the numbers (780 flags / 205,310 phantom units at 10:00 on 18 Aug; 760 of them had `new_qty ≈ prev_qty / 2`, the halving signature). If you see a mass-halving burst in `shopify_adjustment_flags`, suspect this, not a stock event.

**Standing invariant probe:** `select * from check_shopify_pfs_integrity(array['81929470191'])` → `(checked_skus, mismatched_skus, phantom_units, sample_skus)`. Called daily by `/api/cron/schema-check`. **Use this first** on any future qty-variance question instead of re-deriving the comparison SQL above.

**The adjustment-watch aftershock is now guarded** (commit `7f693d5`, separate session). The watch (1) refuses to diff against a snapshot the probe says is corrupt and **skips the baseline write** while corrupt — leaving the baseline at last-known-good is what makes the eventual correction a no-op rather than a phantom drop — and (2) suppresses per-owner @-mentions when ≥50 flags AND ≥2% of the catalogue fire in one run. The 776 false flags from the 10:00 batch were bulk-dismissed with `acknowledged_by = 'system:doubling-artefact-review'` (reversible by flipping those back to `open`); `D-PBCC-S1` (180 → 0, zero sales velocity) was left open as the one genuine drop. General lesson: **when you repair a corrupted field, check what holds a baseline of it before the repair lands.**

**Fixes, in order (Codex-reviewed):**
1. Unique index on (inventory_item_id, location_id) + `.upsert(..., { onConflict: 'inventory_item_id,location_id' })`. Must dedupe/clear staging *before* creating the index.
2. Defensive dedupe in the swap: `select distinct on (inventory_item_id, location_id) ... order by inventory_item_id, location_id, imported_at desc, id desc` as an inner subquery, so BOTH aggregates see one row per key. Note `imported_at` is the cycle's `run_started` for every row, so duplicates tie and the `id` tiebreak is arbitrary — the upsert in (1) is what actually makes recency correct.
3. Checkpoint the offset after **each batch**, add a run lease/advisory lock (there is none today), and check the state-upsert error results (currently ignored). Give the swap its own `phase` so a fresh invocation starts with the RPC — just moving it to another 60s endpoint relocates the timeout rather than fixing it.

**`sum(distinct available)` is WRONG** — confirmed. It dedupes *quantities*, not locations: two legitimate locations holding 10 each collapse to 10.

**Other consumers of the corrupt field**: `/api/cron/shopify-adjustment-watch` (now guarded, see above), `/api/isf-search` and xref/purge SQL patches (**still unguarded** — they read `inventory_qty_pfs` with no integrity check). Related: [[project_inbound_portal]].
