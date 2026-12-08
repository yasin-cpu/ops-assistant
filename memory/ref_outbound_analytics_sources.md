---
name: ref-outbound-analytics-sources
description: Which table to use for outbound volume analysis over what window, plus the demand→dispatch conversion ratios
metadata:
  type: reference
---

No single table covers 52 weeks of outbound. Use this map:

- **`sku_daily_sales`** — daily units ordered per SKU (Shopify analytics, `data_source`
  shopifyql + shopify_orders_fallback). Starts **26 May 2025**, so it is the ONLY
  source with 52+ weeks of history. It is *demand* (order date), not dispatch.
- **`shipment_lots`** — order-level dispatch, one row per line shipped. Complete only
  from **18 May 2026**; earlier rows are the lot-only backfill and undercount by ~30%.
  Use for orders, lines, units-per-order, SKU velocity, day-of-week.
- **`returns`** — from 23 Feb 2026, dated by *processing* not receipt.
- **`shopify_orders`** — only a rolling ~2-month window, re-imported wholesale. Not history.
- `pipeline` — from 30 Apr 2026; good independent check on daily dispatch counts.

**Demand → dispatch ratios**, measured over the 17 stable weeks 1 Jun – 21 Sep 2026
(each within ±3% week to week — reliable for backcasting the pre-18-May window):

| per unit of demand | ratio |
|---|---|
| units dispatched | 0.9733 |
| orders dispatched | 0.3410 |
| lines picked | 0.8397 |

**Gotchas.** `sku_daily_sales` has a one-day sync hole at **2026-02-04** (1,513 units vs a
~12,000 norm) that dents the w/c 2 Feb week. Weeks beginning 18 and 25 May 2026 are
catch-up weeks (dispatch > demand) after a two-day dispatch stop — exclude them from any
calibration. See [[ref-gxo-stock-file-generations]] for the parallel lot-only problem on
the stock file.
