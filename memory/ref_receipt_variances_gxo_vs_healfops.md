---
name: ref_receipt_variances_gxo_vs_healfops
description: /trace Receipt variances tab — GXO's receipt file vs HealfOps per PO line; 366 lines / 72,329 units of receipts missing from the GXO file explain all positive variance
metadata:
  type: reference
---

`trace_receipt_variances(p_min_abs, p_class)` → **/trace → Receipt variances** tab.

The reconciliation's Inbound comes from GXO's **"PO Receipt Today w/ Lot Expiry Ref"** export (`trace_inbound`) — the only receipt source carrying **lot and batch**, so it can't be replaced. HealfOps holds the received quantity. Nobody compared them until 23 Sep 2026.

**54,405 lines compared; 42,885 agree within 1 unit (78.8%).**

| Class | Lines | Units |
|---|---|---|
| **GXO file short of HealfOps** | **123** | **+51,608** |
| **HealfOps received, nothing in file** | **243** | **+20,721** |
| GXO file over HealfOps | 1,769 | −54,653 |
| GXO received, HealfOps shows 0 | 8,670 | −328,092 |
| GXO received a SKU not on the PO | 715 | −35,505 |

**The actionable pair is 366 lines / 72,329 units** — receipts the reconciliation never saw, so they return as positive variance. SKU-level positive variance estate-wide is **44,813**, so this more than covers it. **The positive side of the reconciliation is a receipt-feed completeness problem, not a warehouse one.**

**Don't take `healfops_zero` to GXO** — biggest by units but 259 of its 2,290 POs are parent POs whose receipts may sit on children (`childPurchaseOrderIds` in raw would settle it).

**Fallback (GXO-with-lot primary, HealfOps top-up):** viable — all 366 lines datable via `last_received_at`, 56,111 units inside the 17 May window. The only real limit is that the top-up has **no batch** (HealfOps is PO+SKU grained), so it lands on the blank batch: right for the SKU view, reintroduces batch-attribution noise for the batch view. Keep it behind an explicit toggle.

Method: universe is POs in both systems (HealfOps predates the file's 2 Jan start; including those invents ~1.2M units of fake shortfall); UK receipts only.

See [[ref_healfops_receipt_data]], [[ref_trace_batch_rekey_variance]].
