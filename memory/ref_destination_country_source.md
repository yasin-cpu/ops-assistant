---
name: ref-destination-country-source
description: Where to get an order's shipping DESTINATION country — ShopifyQL shipping_country, because no portal table carries it and order search ignores country filters
metadata:
  type: reference
---

Nothing in the portal records where an order was **shipped to**. `shopify_orders`
has no country ([[ref-shopify-orders-no-history]]), `shipment_lots` has no country,
and `eu_fulfilled_lines.country` covers Active Ants / EU only
([[project-eu-ops-active-ants]]).

**Use ShopifyQL** (`FROM sales ... GROUP BY shipping_country`) via
`lib/shopify/shopifyql.ts` — the OAuth app's `read_reports` scope covers it, and
analytics reach back years, past the 60-day order cliff. Grab order numbers with
`GROUP BY order_name`, then look the order up in the Admin API if it is inside the
60-day window.

**Gotchas.**
- Admin order search **silently ignores** `shipping_address.country_code:` /
  `shipping_address.country:` — it returns unfiltered GB orders. Never trust it;
  always echo `countryCodeV2` back to check a filter actually bit.
- `billing_country` ≠ destination, and the gap is large (Bahamas: 35 billing vs 2
  shipping over 3y). Pick the one the question means.
- ~2,930 orders over 3y have a NULL `shipping_country`; and UK appears under
  localised aliases ("Wielka Brytania", "Regatul Unit", "Reino Unido").
- Rate limit: ShopifyQL has its own budget — space queries ~4s apart or you get
  bare "Rate limited. Please retry later." errors.
- `FROM fulfillments ... GROUP BY shipping_country` parses but returns no rows;
  prove dispatch from the order's `fulfillments` or `shipment_lots` instead.
