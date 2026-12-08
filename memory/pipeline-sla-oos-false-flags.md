---
name: pipeline-sla-oos-false-flags
description: "Why the Pipeline GXO SLA over-flags OOS orders, and the acceptance-harvest fix approach"
metadata: 
  node_type: memory
  type: project
  originSessionId: 2959b97a-d24f-4cee-9274-885bb7088a55
  modified: 2026-07-27T19:17:16.022Z
---

Pipeline GXO fulfilment SLA (`pipeline_sla_orders_mv` → `pipeline_sla_summary_v4`, route `app/api/pipeline/sla/route.ts`) is DESIGNED to clock from GXO acceptance: `gxo_clock_at = coalesce(override, shopify_fulfillments.fulfillment_requested_at, pipeline.first_seen_at, pipeline.first_picked_at)` → end `min(fulfillment_created_at)`.

**Root cause of false breaches (verified 2026-07-27):** `fulfillment_requested_at` is **0% populated** — a Shopify *Fulfillment* has no request stamp, and the *FulfillmentOrder* object is **scope-denied** for our app. So the clock silently falls back to WMS `first_seen_at` (≈ order placement), charging OOS stock-wait to GXO. Live impact: ever-backordered orders median placed→ship 140h vs picked→ship 28h; the visible false flags are ~1,697 open-overdue orders indistinguishable from stock-blocked. NOTE: the ever-backordered exclusion (`has_backorder = pipeline_is_backorder(line_status) OR first_backorder_at is not null`) IS already live and cleaned up shipped breaches (45/241,957).

**ACTUAL fix shipped (2026-07-27) — NOT the acceptance clock.** The acceptance-harvest shadow (`/api/admin/gxo-acceptance-harvest`) returned `would_clear: 0` — disproving the OOS/acceptance theory for the open population. Root cause was instead a **`shopify_fulfillments` coverage gap**: the MV end stamp `first_dispatch_at` read ONLY `fulfillment_created_at`; a historical sync outage (~27d stale, restored 19 Jun) left a late-Apr→early-Jun hole, so orders that shipped next-day per WMS looked open for ~60 days = false breaches. Fix = coalesce `pipeline.first_shipped_at` (WMS, 98% cov, median 0.7h from the Shopify stamp) as the dispatch fallback in `pipeline_sla_orders_mv`. Verified: open-overdue 1,697→76, **warehouse (GXO-accountable) SLA 99.98%**, order_fulfillment (customer clock) 99.21%. This is now a working two-clock model (warehouse_sla vs order_fulfillment_sla panels).

**Dormant infra (built, NOT wired to headline):** `pipeline_gxo_acceptance` ledger + `lib/shopify/gxoAcceptanceSync.ts` + `/api/admin/gxo-acceptance-harvest` harvest the true "accepted the request for fulfillment" stamp from Shopify order-timeline BasicEvents (fulfillmentOrders is scope-denied). Coverage ~90% on the tested batch. Available if start-clock fairness is later needed; don't use `first_picked_at` as start (flatters GXO). Split-order end = first-dispatch (decided). Durable alt: request Shopify `fulfillmentOrders` scope. Lesson: verify-then-fix — the shadow proved the first hypothesis wrong before it shipped. See [[external-review-verify-then-fix]].
