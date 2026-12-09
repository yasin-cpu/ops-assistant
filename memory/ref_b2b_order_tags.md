---
name: ref-b2b-order-tags
description: B2B orders are tagged b2b-COGS / b2b-marketing / b2b-consignment in Shopify, not "B2B"; FedEx Domestic lane is not a B2B proxy
metadata:
  type: reference
---
Shopify B2B orders carry `b2b-COGS` (wholesale, ~100/month), `b2b-marketing` (samples, mostly EU via Active Ants) or
`b2b-consignment`. Plain `B2B` has 0 orders (checked 9 Dec 2026). Most are draft orders ("Draft Orders" app) with a
"B2B shipping" line. Tags aren't stored in any portal table: query Shopify Admin GraphQL `tag:'b2b-COGS'` with the
portal token (`shopify_oauth_tokens`, shop `how2go.myshopify.com`; API needs no `customer` fields, no read_customers).

Don't use FedEx Domestic (`90005000`) as the B2B proxy: most of that lane is B2C bulky single items. Oct–Dec 2026,
42% of GXO-dispatched b2b-COGS orders went Royal Mail (27 despite a B2B shipping line; 47 had a B2C line chosen).
`reseller` / `optibac-reseller` tags are B2C-style, ship RM, and are not B2B.
Cost basis and figures: `notes/b2b-fulfilment-cost.md` (local only; lists order numbers). See [[project-pnl-module]].
