---
name: project-eu-ops-active-ants
description: /eu Active Ants EU ops dashboard — third portal area; 60-day order horizon is the big caveat; cost workbook imported not live; EU P&L + per-SKU cost built on a fulfilled-line register
metadata:
  node_type: memory
  type: project
  originSessionId: 1f4df81d-f3ca-493b-8372-27908862ceab
  modified: 2026-12-18T12:41:36.415Z
---

**EU Ops (Active Ants)** — third area of inbound-portal at `/eu`, alongside
logistics and relabelling, added 21 Oct 2026. Ported from Harry's standalone
dashboard (Claude artifact + Vercel `active-ants-eu-ops`). Harry leads EU
logistics and owns the business rules; Yasin owns the portal implementation.

Active Ants (AA) is the 3PL in the Netherlands fulfilling EU/DE Shopify orders.
Shopify location **90140672239**. Six pages: Overview, Despatch SLA, Warehouse
OTIF, Open Orders, Pre-orders, Cost per Order, P&L. Rules live in `lib/eu/*` and are
documented in `docs/eu-ops.md`; `lib/eu/sla.test.ts` is the specification.

**Why:** replaces three hand-built reports (daily despatch SLA, open-orders
exceptions, monthly cost variance).

**How to apply:**
- Pages read **live Shopify** via the portal's own installed app, cached 2 min.
  Since 22 Oct 2026 `/api/cron/eu-ops-snapshot` (06:10 UTC) writes
  `eu_open_order_snapshots` (register of open orders) + `eu_daily_metrics`
  (daily SLA/OTIF/open/pre-order figures) — the only history behind /eu, and
  the basis for a week-on-week trend.
- **The 60-day horizon is the live risk**, now *mitigated not solved*: an order
  that disappears within 3 days of the horizon is flagged `beyond_horizon`
  rather than assumed shipped, and listed on the Overview as "Lost to Shopify's
  60-day limit" until a human closes it in Shopify. Oldest open AA order was 54
  days on 22 Oct 2026. Real fix = apply for `read_all_orders`, which is a scope
  on **the portal's own Shopify app — NOT Harry's** (easy mistake; Harry owns
  the EU rules and the cost workbook only). See
  [[ref-portal-shopify-app-scopes]] and [[ref-shopify-orders-no-history]].
- **Cost per Order and the P&L read IMPORTED tables, not the live Sheet.**
  `scripts/eu-import-aa-costs.ts <file.xlsx> --write` loads Harry's workbook
  into `eu_aa_invoice_lines` (497 invoice lines, the EU equivalent of
  `pnl_line_items`) + `eu_aa_cost_lines`. Decided 22 Oct 2026: a service
  account would put a rotatable key in Vercel to read a file that only changes
  when Harry adds a month. `lib/eu/google.ts` is kept, unused, for the day it
  is automated. Caveats in [[ref-eu-aa-cost-workbook]].
- **`eu_fulfilled_lines` is the per-SKU driver register**, filled by the same
  06:10 cron from a Shopify query scoped by `fulfillment_location_id` — the
  authoritative "AA shipped this" test, and the only one carrying country.
  It exists because NOTHING else links an EU order to a SKU: `sku_daily_sales`
  has 17 months of SKU units but no region column, `shopify_orders` is
  line-item level but has no country and is truncated every 15 min, and
  `shopify_fulfillments`' `skus` column is vestigial (1,307 of 788,103 rows,
  one week in May 2026). Drivers DECAY with the 60-day horizon — measured
  22 Oct 2026: Sept 100% recoverable, Oct 100%, Aug 21%, May–July gone.
  Rows carry `source`: `shopify-live` has a country, `fulfilments-join` was
  recovered by carrier and has none — never mix them in a country cut.
  **Read `fulfillmentLineItems` from fulfilments raised AT the AA location, not
  the order's own `lineItems`** — order lines are what was ORDERED, so a split
  order (`split-PFS-AA`) attributes PFS's lines to AA and an edited order keeps
  pre-edit quantities. And the capture window must be the WHOLE visible horizon
  (58 days), not a shorter recent one: filtering `created_at:>=45 days` silently
  dropped long-held pre-orders shipped late, which is precisely what the
  register exists to prevent. Both found in Codex review 22 Oct 2026.
  The import takes `--year` because tabs carry no year; without it a 2027 "May"
  tab silently replaces May 2026 and sorts before Sept 2026.
- **Per-SKU cost is arithmetic, not allocation.** AA bill a published unit rate
  against a named driver and the invoice's `Kosten per` column says which, so
  unlike GXO (pooled labour, `stageAllocate`, assumptions) there is nothing to
  model. Rates are DERIVED from the invoice (total / quantity), never
  hardcoded. Sept: €836 per line + €168 per item attribute to a SKU with no
  assumption; €12,351 is per SHIPMENT (exact per order, but splitting across a
  basket is a choice — /eu/pnl reports it separately rather than smearing it).
  Per-order figures EXCLUDE one-off setup fees because the €6.76 business case
  does; including them read May as €181/order.
- Carrier cut-offs are a **table in code** (`lib/eu/cutoffs.ts`), transcribed
  from Harry's "EU Final Mile Simplified" sheet, because the sheet keys
  countries by hand-typed name ("Sweeden", "Czech Rebublic", "ROI") and an
  unmapped spelling drops a destination from the SLA silently. NL overridden to
  21:30 (sheet still says 23:59). `EU_FINAL_MILE_CSV_URL` reads it live instead.
- Open questions for Harry are listed at the end of `docs/eu-ops.md`.
- **AA data warehouse (Snowflake, run by Paxon)** — service user `CLIENT_1764`,
  key-pair auth (SNOWFLAKE_JWT), host `astunbh-ln60614.snowflakecomputing.com`.
  Unencrypted key pair generated 25 Nov 2026 at `~/.keys/activeants/` (private
  `.p8` never leaves; goes into Vercel env when the sync is built). Public key +
  fingerprint first sent 25 Nov 2026 but BOUNCED (typo `tsupport@`); resent to
  itsupport@activeants.com 15 Dec. **Live since 15 Dec 2026** (Roland Schoofs,
  AA IT): fingerprint matches, role `CLIENT`, warehouse `WH_EXTERN_PRD`, all
  views in schema `IA_EXTERN`, row-filtered to client 1764. Database name not
  given; discover with SHOW. "MAYA" (Harry's word) = AA's platform.
  **Tested 18 Dec 2026:** auth works (account `astunbh-ln60614`, Azure West
  Europe), but SELECT grants exist only on **DWH_DEV**.IA_EXTERN (19 views);
  DWH_PRD/ACC/TST.IA_EXTERN show 0 views. Our client-scoped views are all
  empty; `PurchaseOrderItem` (2.16M) and `PurchaseOrderItemReceiveItem`
  (3.48M) return rows, likely unfiltered other-client data — don't use them,
  flagged to AA. Full grant list (36) confirms SELECT only on DEV views; FUTURE
  grants exist on all 4 DBs' IA_EXTERN views, so PRD views likely predate the
  future grant and need a one-off `GRANT SELECT ON ALL VIEWS`. PO item views
  have no client column and their parent `PurchaseOrder` returns 0, so the
  rows can't be ours. Probe scripts were in session scratchpad.
  **18 Dec 2026 (Roland):** DWH_DEV IS the correct database for now; PRD
  grants come when AA activate DWH_PRD. He fixed the row filter same day: now
  Order 16,663 / Shipment 17,481 / OrderItem 23,947 / StockMutation 46,850 /
  ShipmentStatusUpdate 87,342 / Stock 2,524 / Inbound 280 / ReturnItem 438,
  Product 20,217 (1 ClientId). **Full history from 23 Apr 2026 to minutes
  ago — no 60-day horizon**, so this can replace/validate the Shopify-based
  /eu reads. PO item views still unfiltered (PurchaseOrder=2, items=2.16M);
  Roland "will check".
  **AA vs /eu reconcile, 18 Dec 2026:** AA Shipment (16,304 orders) vs
  `eu_fulfilled_lines` (14,337): 14,327 match, ship date same day for 94%,
  country agrees except ES↔IC (Canaries). Pre-Aug gap = known horizon decay.
  Since Sep, 776 #H orders AA shipped are missing from /eu (~5%, rising: 47
  Sep → 353 Dec, 259 to Romania). Shopify sample of 100: 68 have **no EU/DE
  tag** (AA_SCOPE in lib/eu/constants.ts requires `tag:EU OR tag:DE`), 3
  refunded, 18 should have been captured (unexplained, often AA_PFS_split), 11
  not visible in Shopify. #G- orders (810, Jun–Aug) are a separate prefix.
  Join AA on ExternalOrderNumber ("#H-3168485") by digits.
  **Fixed 18 Dec 2026 (f9d69a6):** AA_SCOPE dropped the EU/DE tag filter;
  scope is now AA location + not refunded + not test (+439 shipped orders
  since 1 Nov). Register backfills from the next 06:10 cron within the 58-day
  window. The 18 "should be captured" orders are still unexplained. Docs:
  developer.activeants.com/docs/datawarehouse/serviceaccounts.
  **Mirror live 18 Dec 2026 (cbdecce):** `/api/cron/eu-aa-sync` hourly at :20
  copies 12 views into `aa_*` (patch 2026-12-18a), all backfilled with counts
  matching AA's distinct ids. **Needs `AA_SF_PRIVATE_KEY` in Vercel** (contents
  of ~/.keys/activeants/AA-Snowflake-rsa_key.p8), which Yasin adds himself. Until
  it's there the cron fails and watchdog `aa-dwh-sync` flags it. Wired into /eu:
  SLA/OTIF use AA shipping_date and created_on (= release for held orders,
  checked on #H-2935035) with Shopify as fallback; Overview has an AA section
  (reconcile/returns/short-dated lots via `eu_aa_panels()`, 18c); Open orders
  has an "At Active Ants" column; Warehouse OTIF has weekly AA history (real
  hours). `eu_backfill_fulfilled_from_aa()` (18b) put 1,957 orders / 3,011
  lines into eu_fulfilled_lines as source 'aa-dwh' and runs on every sync;
  carrier on those rows is AA's method name ("GERMANY DHL"). Clock trap:
  everything is Amsterdam wall clock except Order.ModifiedOn (UTC), so Order is a
  full snapshot read. InboundItem repeats 239 rows verbatim; deduped per id.

**18 Dec 2026 (21de4ef):** SKU Cost no longer blends: drivers come from aa_* (lib/eu/skuAllocateAa.ts). Storage = location-weeks × per-location-type rate (AS1 0.32, AS2 0.16, AS4 0.08, AS8 0.05, pallet 2.45, DG 0.86, shelf 0.58/0.16, DLA 3.31 €/wk) via eu_aa_storage_by_sku; packaging SKUs' storage goes to per-shipment. Carrier = invoice €/parcel per exact shipping method. Register fallback only for months with no AA shipments. New /eu/warehouse-data (insights + aa_* explorer). Known tie gaps Oct: fragile 1.71, XL 0.33, storage 0.78 (billing weeks ≠ calendar month).
