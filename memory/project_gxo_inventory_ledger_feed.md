---
name: project-gxo-inventory-ledger-feed
description: GXO live stock-movement push feed (IA/IQ) wired into inbound-portal via HealfOps; receiver + 24 seeded reason codes built, relay live since 7 Sep 2026 but failing auth
metadata:
  type: project
---

GXO pushes every warehouse stock movement as near-real-time JSON batches
(`{InventoryLedger:[...]}`) to HealfOps. As of 28 Aug 2026 inbound-portal has a
receiver at `POST /api/gxo/ledger` (bearer `GXO_LEDGER_TOKEN`), landing raw into
`gxo_inventory_ledger` keyed on GXO's TransactionID. Views feed
`trace_reconcile` alongside the older file-upload tables. Spec + handover:
`docs/gxo-inventory-ledger-feed.md`.

**Why:** the feed is the missing inbound + adjustments legs of the batch
traceability model ([[project-trace-dashboard]]), and the IQ put-aways are
event-timestamped — unlike `wms_location_first_seen` / `r_receipts`, which can
only stamp the hourly file a row first appeared in.

GXO's 24 IA reason codes are seeded. Their NS/SH prefix is GXO's own liability
split — SH = shrinkage on GXO's account, NS = client-driven — stored as
`gxo_reason_codes.liability_class` (10 SH / 14 NS). That is a billable cost
lever, relevant to [[project-pnl-module]]. Only 785 (Manual IA Delivery) and 786
(POSM Inbound Delivery) are receipts; the list contains NO plain goods-receipt
code, so ordinary PO receipts either arrive with a blank reason code or do not
come through this feed at all — **answered 4 Sep 2026**: ordinary PO receipts
arrive via GXO's separate daily "PO Receipt Today w Lot Expiry Ref" email export,
ingested to `trace_inbound` (see `docs/trace-inbound-receipts-ingest.md`), not
through the IA ledger at all.

**HealfOps sends the token BARE** (`Authorization: <token>`, no `Bearer`) —
their house convention, same as their PO API. The endpoint accepts both forms
since 7 Sep 2026. Diagnosing this feed: **307 means the request never reached
the route** (middleware redirect — bad/missing Authorization header, or not a
POST), **401 means it reached the route and the token value is wrong**. The
relay pushes hourly at :59 UTC with a large retry burst.

**How to apply:** the relay is live and reaching the endpoint; as of 7 Sep the
outstanding item is that HealfOps' token value does not match Vercel's
GXO_LEDGER_TOKEN (401s, zero rows). Three things stay unvalidated until
the first real batch: whether `TransactionQuantity` is signed (every code is
seeded sign=NULL for that reason — forcing a direction breaks reversals that
reuse a code with the opposite sign), whether `LotNumber` carries a supplier
batch or a GXO LPN (the two-namespace trap in [[project-trace-dashboard]]). (Where
ordinary PO receipts live is now settled — see above.)
