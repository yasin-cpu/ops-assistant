---
name: project-eu-ops-active-ants
description: /eu Active Ants EU ops dashboard — third portal area; 60-day order horizon is the big caveat; cost workbook imported not live; EU P&L + per-SKU cost built on a fulfilled-line register
metadata:
  node_type: memory
  type: project
  originSessionId: 1f4df81d-f3ca-493b-8372-27908862ceab
  modified: 2026-11-25T12:09:14.379Z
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
  fingerprint sent to Roeland Lengers (AA) 25 Nov 2026; awaiting account
  creation + role/warehouse/database/schema names. Docs:
  developer.activeants.com/docs/datawarehouse/serviceaccounts.
