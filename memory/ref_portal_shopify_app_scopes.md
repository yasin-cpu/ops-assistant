---
name: ref-portal-shopify-app-scopes
description: inbound-portal's installed Shopify app — exact scopes, the hard 60-day order horizon, and what it CAN read (country, tags, metafields)
metadata:
  type: reference
---

The portal's installed Shopify app (`public.shopify_oauth_tokens`, store
`how2go.myshopify.com`, installed 15 May 2026) holds exactly:

`read_fulfillments, read_inventory, read_locations, read_orders, read_products, read_reports`

**Verified 21 Oct 2026 by direct probe — it CAN read** (no Protected Customer
Data block, contrary to what `lib/shopify/bulkOperations.ts` comments imply for
*email/customer*, which genuinely are blocked):
- `shippingAddress.countryCodeV2`
- order `tags`
- `events(query:"action:fulfillment_success")` with `appTitle`
- variant metafields (e.g. `custom.eu5_preorder_date`)
- `inventoryLevel` at a named location
- the `fulfillment_location_id:` search filter

**The hard limit is the 60-day order horizon.** No `read_all_orders`, so
Shopify returns *nothing at all* before ~60 days. Binary-searched 21 Oct 2026:
`created_at:<2026-08-22` returned rows, `<2026-08-20` returned empty. This is a
silent cliff — rows vanish rather than erroring.

**How to apply:** before building anything on open/aged Shopify orders, check
whether it needs more than 60 days of history. If it does, the only fix is
applying for `read_all_orders` (Shopify Data Protection review, 1–3 weeks).
`shopify_orders` in Supabase accumulates beyond 60 days, but carries **no tags,
no country, no fulfilment location and no events** — see
`lib/shopify/bulkOperations.ts`. Used by [[project-eu-ops-active-ants]].
