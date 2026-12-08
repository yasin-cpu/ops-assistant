---
name: ref-pipeline-missing-unsent-lines
description: pipeline only carries lines GXO was GIVEN; find never-sent lines via shopify_orders.fulfillable_quantity
metadata:
  type: reference
---

`pipeline` holds only the order lines GXO's order processor actually pushed. A line that was never pushed is absent from **every** snapshot, so an order can read "all lines shipped / too late to cancel" while the customer is still owed something.

Find them with `shopify_orders.fulfillable_quantity > 0` (and `cancelled_at is null`) compared against the SKUs the order has in pipeline across all snapshots. This is the across-an-order counterpart to the across-time gap in [[ref-trace-baseline-is-wms-position]]-style snapshot reasoning: a shipped line leaves the open-order file, so pipelineSkus must span every snapshot or shipped lines get mislabelled "never sent".

Found 5 Nov 2026 via #H-2880520 and #H-2881235. Both were stuck on the same SKU: **USTOUK-PADPTR** (US to UK Power Adapter) — **78 orders still owe it, GXO's file has it on 2**, i.e. it is systematically not integrating, probably a non-PFS location assignment. Not yet investigated (Yasin deferred it 5 Nov 2026).

Caveat when scanning unfulfilled lines generally: the largest counts are virtual/subscription SKUs (`SUB-GHOST`, `MONTHLY-VIRTUAL-HEALF-04`, `ANNUAL-VIRTUAL-HEALF-04`) that correctly never ship. Exclude them before treating a count as a problem.

See `lib/cancellations/outstandingLines.ts`.
