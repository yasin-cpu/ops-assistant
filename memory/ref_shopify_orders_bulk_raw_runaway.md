---
name: ref-shopify-orders-bulk-raw-runaway
description: Shopify orders bulk sync stalled 27–28 Oct 2026 — raw table hit ~23.9M rows; fixed with TRUNCATE RPC + idempotent byte-boundary ingest
metadata:
  type: reference
---

`shopify_orders` stopped refreshing at 27 Oct 2026 11:03 and nothing alerted for 26h. `shopify_orders_bulk_raw` had grown to ~23.9M rows (a 60-day pull is ~250k): a download tick killed between insert and offset checkpoint re-inserted the same range next tick, and slower inserts on a bigger table made it a runaway. Then the 12h download window expired and the submit-phase clear (row-by-row PostgREST delete) timed out every 15 min, returning 500 with no log.

Fixes 28 Oct (`5b0dad9`, `c0ab55c`, patch `2026-10-28h`): `truncate_shopify_orders_bulk_raw()` RPC + alert on failure; jsonlStream splits on bytes so the offset lands on a line boundary (it used to drop one line per tick); upsert ON CONFLICT DO NOTHING on unique `(node_type, node_id)`.

**How to apply:** if `shopify_orders` looks stale, check `shopify_sync_state` (entity_type='orders') `phase_label` / `last_error` and the raw table's estimated count first. Related: [[ref-shopify-orders-no-history]], [[ref-watch-the-source-not-the-worker]].

**24 Nov 2026 repeat (different cause):** froze 03:03–16:46 UTC. Swap RPC failed with `lock timeout` (TRUNCATE shopify_orders behind a reader); every resume tick then hit GCS 416 at EOF and hung on an awaited `res.body.cancel()` with no log, dying at 300s, until the 12h stale-download guard resubmitted. Fixed `5e4dbfe` (no awaited cancel, per-tick log line, `shopify-orders-upstream` watchdog on newest `order_created_at`). Slack #inboundportal-alerts had the real error ("swap RPC failed") — read it before Vercel logs.

**26 Nov 2026 repeat:** swap lock timeout at 11:16 again — cause was `refresh-pipeline-sla` (hourly at :15, ~120s MV refresh reading `shopify_orders`) colliding with the :15 bulk tick's TRUNCATE. Moved that cron to :07 (`deee1f8`). Swap is one transaction, so a failed swap leaves the previous snapshot intact (stale, never half-swapped); the next tick retried and recovered.
