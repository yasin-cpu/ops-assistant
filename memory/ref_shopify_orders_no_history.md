---
name: ref-shopify-orders-no-history
description: shopify_orders is TRUNCATED and refilled from a 60-day pull every 15 min — the portal keeps no order history, despite a code comment claiming it accumulates
metadata:
  type: reference
---

`public.shopify_orders` holds **only the last 60 days**, permanently. The
ingest (`/api/cron/shopify-orders-bulk`, every 15 min) finishes by calling
`swap_shopify_orders_from_staging`, which runs
`truncate table public.shopify_orders` and refills it from the 60-day staging
pull. Verified 22 Oct 2026: oldest row `2026-08-23`, exactly the window.

**A comment in that cron claimed the opposite** — "shopify_orders accumulates
over time — Shopify caps the PULL window, not what we KEEP. In 1 month we have
90 days of usable history" — and that claim was *the stated reason* for not
requesting the `read_all_orders` scope. It was never true. Corrected in place
22 Oct 2026 (commit b4aa265).

**How to apply:** never assume the portal has order history beyond 60 days —
it has none, anywhere, and will never grow any. `shopify_orders` also carries
no tags, country, fulfilment location or fulfilment events (see
[[ref-portal-shopify-app-scopes]]), so it cannot back order-level dashboards.
Anything needing a longer window must either get `read_all_orders` or snapshot
what it needs into its own table while the orders are still visible — the
pattern [[project-eu-ops-active-ants]] uses via `eu_open_order_snapshots`.

Also note: `scripts/gen-expected-schema.mjs` parses **`supabase/migration.sql`
only**, not `supabase/patches/`. A new table must be appended to
`migration.sql` or the schema-drift check will never verify it exists.
