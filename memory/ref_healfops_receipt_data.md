---
name: ref_healfops_receipt_data
description: HealfOps holds per-line receipt timestamps and quantities — use healfops_po_products.last_received_at, and check healfops_pos.raw for fields the flat mirror drops
metadata:
  type: reference
---

**HealfOps is the PO system of record for received quantity, and it IS fully dated.**

`healfops_po_products` (flattened from `healfops_pos.raw->'products'`):
- `received_qty` / `received_uk_qty` / `received_eu_qty` — **cumulative** per PO line
- **`last_received_at`** — per-line receipt timestamp. **100% populated** on lines with a receipt (43,819/43,819), from 2026-01-13 to live. Persisted 23 Sep 2026.
- `qty_difference` / `uk_qty_difference` — HealfOps' own shortage measure; 9,472 lines non-zero

**Always check `healfops_pos.raw` before concluding a field doesn't exist.** The flat mirror is a hand-maintained subset and has repeatedly dropped fields that were on the wire. Raw also carries: `actualDeliveryDate`, `firstCheckInAt`, `lastCheckInAt`, `checkInTimestamps` (array), `lastPutAwayAt`, `putAwayStatus`, `checkInStatus`, `checkInFlaggedIssues` (e.g. `[Shortage, Order quantity discrepancy, Overage]`), `childPurchaseOrderIds`, `parentPurchaseOrderId`, `isChildPO`.

**PO id mapping:** `healfops_pos.id` = `PO-101740`; `trace_inbound.po_key` = same; `trace_inbound.po_number` = `UK-101740`; `gxo_po_number` = GXO's own ref (`48645941`) — that last one is what GXO can actually look up.

**UK receipts:** prefer `received_uk_qty`, else `received_qty − received_eu_qty`. 22,595 older lines have UK null (pre-split); only 357 lines carry EU receipts.

Lesson: this was the third mirror-drops-a-field bug in three days (see [[ref_shopify_lot_requirement_flag]], [[ref_gxo_ledger_iq_transactions]]). When a feed "lacks" a field, read the raw payload first.

See [[ref_receipt_variances_gxo_vs_healfops]].
