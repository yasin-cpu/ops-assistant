---
name: ref-pipeline-split-origin
description: pipeline.gxo_order_number is a fulfilment request raised by the order processor — it determines whether a split shipment was created upstream or by GXO
metadata: 
  node_type: memory
  type: reference
  originSessionId: f9c4858a-e86d-4878-98b2-280d2557b544
  modified: 2026-08-28T14:47:33.294Z
---

In `public.pipeline`, `gxo_order_number` is a **fulfilment request raised by the
Shopify-side order processor**, not a GXO packing artefact. `container_id` is
what GXO packed. This distinction decides who owns a split shipment:

- `gxo_orders > 1` → the processor asked for the order in pieces. The split was
  created **upstream, before GXO saw it**; GXO cannot consolidate two orders it
  was asked for separately. Visible in the Shopify order timeline as repeated
  "GXO Order Processor requested fulfillment of N items" events.
- `gxo_orders = 1` with `containers > 1` → GXO got one request and used more
  than one box. The **only** case where the extra parcel is GXO's own decision.

Per-request timing comes from `min(order_date)` per `gxo_order_number` (the date
GXO booked the request — reliable at day grain). `first_seen_at` is upload time,
not arrival time, so sub-day request spans are quantised to the upload cadence
(~hourly) — usable as colour, never as a classification input. See
[[ref-shopify-pfs-qty-doubling]] for the other pipeline-vs-Shopify gotcha.

Worked example: `#H-2741170` — requests raised 27 Aug 20:00 and 28 Aug 07:00,
both containers shipped at the identical second. A split, but entirely upstream.

Ship-date spread is a *symptom*, not a cause: a same-day ship can still be a
processor split (as above), and a multi-day ship is usually stock, not GXO.

**Why:** the original Splits-tab classifiers had this inverted, so every
"GXO fault" number reported before 28 Aug 2026 counted upstream processor splits
while real GXO pack splits sat hidden in the "necessary" bucket.

**How to apply:** any split analysis must key on request count first. Live
implementation is `public.pipeline_split_causes` — see
[[project-splits-cause-taxonomy]].
