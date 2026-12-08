---
name: ref-shopify-unfulfilled-quantity-trap
description: lineItem.unfulfilledQuantity = 0 does not mean the line shipped; check fulfillments' line items instead
metadata:
  type: reference
---

On the Shopify Admin API, `order.lineItems.nodes.unfulfilledQuantity = 0` reads like
"this line is fulfilled" but also goes to 0 when the line's fulfilment order is
closed, cancelled or moved — so a never-shipped line can show 0.

Caught 10 Nov 2026 on `#H-3017247`: BALA-POWER-CHAR showed `quantity 20,
unfulfilledQuantity 0`, yet the order's eight fulfilments contain **no**
BALA-POWER-CHAR line and `shipment_lots` has no dispatch row — it was a real,
still-open backorder.

**How to apply.** Prove a line shipped from
`fulfillments { fulfillmentLineItems { quantity lineItem { sku } } }`, or from
`shipment_lots`. Treat `unfulfilledQuantity` as a hint only.

Note the portal's app has no `read_all_orders`, so orders older than ~60 days return
nothing at all from the API (see [[ref-portal-shopify-app-scopes]]) — and it lacks
`read_merchant_managed_fulfillment_orders`, so `fulfillmentOrders` is access-denied.
For anything older, use `shopify_fulfillments` (order-level, keeps history) plus
`shipment_lots`. Related: [[ref-pipeline-rekey-ghost-lines]].
