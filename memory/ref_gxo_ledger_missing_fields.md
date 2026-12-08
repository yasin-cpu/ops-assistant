---
name: ref-gxo-ledger-missing-fields
description: "gxo_inventory_ledger carries NO location and its document_number is NOT an order number — two features that look feasible but are not, verified Oct 2026"
metadata:
  node_type: memory
  type: reference
  originSessionId: 567c62ec-eb7d-4d46-a21e-039e1a72e267
  modified: 2026-10-15T16:45:06.140Z
---

Two fields people keep assuming `gxo_inventory_ledger` has. It does not, and
both were checked against the full table, not a sample — don't re-investigate.

**No location, anywhere.** GXO sends exactly ten fields: TransactionID,
TransactionType, Reasoncode, WarehouseID, SKU, UPC, LotNumber,
TransactionQuantity, EventDate, CustomAttributes. Across all 159,775 rows the
only CustomAttributes entry ever sent is `DocumentNumber`. So **"what was
adjusted off the expiry location"** is unanswerable from this feed — there is no
bin on any movement, and no filter to add.
`wms_stock` does have `location` (incl. `EXPIRE D`, `DAMAGE D`, `DISCONTINU`,
`RETOUR`) but is a full-replace snapshot with one `imported_at`, so no history
to diff either; `gxo_stock_snapshots` keeps daily history but rolls up to
sku+batch with pick/bulk/other buckets, where `EXPIRE D` collapses into
`qty_other`. Routes to fix it: ask GXO to add location to the relay, and/or
start persisting a daily per-(sku, lot, location) snapshot from the WMS file we
already receive ~22x/day. See [[ref-wms-bad-stock-warehouse]].

**`document_number` is an internal adjustment document, not an order.** Same
8-digit shape and numeric range as `pipeline.gxo_order_number`, which makes it
look joinable. It is not: 0 of 2,000 sampled distinct document numbers matched
either `pipeline.gxo_order_number` or `returns.gxo_order_number`. Separate
number series. So an adjustment **cannot be traced back to the order that caused
it**, which is why outbound-fault adjustments (772 ISF/cancelled, 788
overpick/overship, 789 returns error, 792 cancelled sales order) can be counted
but not attributed. The order-level view lives elsewhere, keyed on
`order_number`: `order_undership_flags`, `order_overship_flags`, `mispicks`,
`shopify_adjustment_flags`. Nothing joins the two halves.

Worth taking to GXO together as one relay ask — location and client/sales order
number. Related: [[project-gxo-inventory-ledger-feed]],
[[ref-gxo-ledger-iq-transactions]].
