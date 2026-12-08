---
name: ref_shopify_lot_requirement_flag
description: The Shopify lot-required flag comes from the LIVE Admin API via shopify_variant_metafields — the Matrixify export was 143 days stale and made the worklist 98.7% false positives
metadata:
  type: reference
---

GXO only prompts for batch + expiry when Shopify's `custom.lot_number` variant metafield is `Y` (78.5% capture vs 7.3% when blank).

**The live source is the store's own OAuth app** — `how2go.myshopify.com` ("Healf"), installed 15 May 2026, in daily use, scopes include `read_products`, which is enough to read PRODUCTVARIANT metafields. Token in `shopify_oauth_tokens`; helper `getShopifyAccessToken()` in `lib/shopify/auth.ts`; API version 2024-01.

Mirrored hourly into **`shopify_variant_metafields`** by `/api/cron/sync-shopify-metafields`. `trace_batch_expiry_gaps` reads it and falls back to the export when empty, returning `lot_flag_source`.

Also defined on the same variant and synced: `custom.is_expiring`, `custom.organic`.

**The mistake worth remembering:** I checked Snowflake (no flag: one DB, one schema, 22 objects) and `shopify_products_api` (no metafields), both correctly, then concluded the frozen Matrixify export was the only source — without checking the OAuth app that was already running daily. It was 143 days stale (last import 2026-05-01) and **744 of 754 flagged SKUs were already `Y` in live Shopify**. Worklist went 752 → 13 on repointing; `lot_state absent` 426 → 0.

Lesson: when a feed looks frozen, enumerate *every* access path to the system, not just the warehouse tables. And a behavioural signal (batched receipts on flagged SKUs stepping 0%→31% Jun–Sep) was pointing at a wrong source, not at partial progress.

Caveat: `shopify_products` is still frozen at 2026-05-01 and still feeds cost, PFS stock and ~40 other columns. See [[ref_shopify_product_status_sources]], [[project_trace_dashboard]].
