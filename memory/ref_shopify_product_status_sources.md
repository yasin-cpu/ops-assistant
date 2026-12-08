---
name: ref-shopify-product-status-sources
description: "In inbound-portal, shopify_products.status (Matrixify upload) is badly stale — use shopify_products_api via shopify_stock.shopify_product_id for lifecycle status"
metadata: 
  node_type: memory
  type: reference
  originSessionId: e272d85d-a606-4077-b18e-1f23052ae8d7
  modified: 2026-08-27T09:43:18.207Z
---

Two tables carry Shopify product lifecycle status (`active` / `archived` / `draft` / `unlisted`) in inbound-portal, and they disagree badly:

- `shopify_products.status` — Matrixify CSV upload, snapshot-per-`imported_at`, **manual cadence → stale**.
- `shopify_products_api.status` — REST-API cron, refreshed ~every 10 min, one live row per `shopify_product_id`. Join path: `pipeline.sku` → `shopify_stock.sku` (latest `imported_at`) → `shopify_product_id` → `shopify_products_api`.

Measured 27 Aug 2026 on the 173 backordered SKUs in the latest pipeline snapshot: the API table called **35 archived + 1 draft**; the Matrixify table called **32 of those 35 archived SKUs 'active'**. Anything gating on the stale status silently misses ~90% of the dead-SKU population.

Consumers still on the stale table (cost / PFS on-hand+committed / metafields aren't on the REST API, so they can't move yet): `lib/stuckOrders.ts` — and therefore the dashboard Stuck Orders tile and `/api/pipeline/filter/stuck` — plus `lib/anomalies/detectors.ts`. `/api/stock` and `/api/pipeline/filter/archived-backorders` use the fresh path.

**How to apply:** for any new "is this SKU off sale?" check, resolve status via `shopify_products_api` and fall back to `shopify_products` per-SKU only when the product_id path can't resolve. Report the unresolved count rather than folding those SKUs in silently. Related: [[project-inbound-portal]], [[ref-shopify-pfs-qty-doubling]].
