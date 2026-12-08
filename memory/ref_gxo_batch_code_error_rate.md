---
name: ref_gxo_batch_code_error_rate
description: "GXO's batch-code error rate ~4% of receipt lines; reason 771 books in PAIRS so counting rows doubles it — count distinct document_number"
metadata:
  type: reference
---

**GXO's own ledger measures their batch-keying error rate.** Reason **771 "NS - Lot correction (=0 VAR)"** is them re-keying a lot they entered wrong; **780** is the same with a quantity move.

⚠ **771 books as a PAIR** — negative off the wrong batch, positive onto the right one. Measured over 180 days to 2026-10-16: 4,407 rows = 2,192 positive + 2,215 negative, net −167 units, across only **2,121 distinct `document_number`**. Counting rows doubles the error count. **Count distinct document_number**, not transactions.

Over those 180 days, against **92,834 receipt lines**:
- **2,121** batch codes GXO caught and corrected themselves (2.3% of lines)
- **1,554** high-confidence mis-keys still standing, 56,566 units (1.7%) — from `batch_integrity_scan`
- **864** more ambiguous (single substituted digit), not safe to action
- → **~4% of receipt lines carry a batch-code error; GXO self-corrects about 58% of them**

771 is also 17.6% of all 25,143 inventory adjustments in the window, so lot corrections are a large share of everything GXO books.

The uncorrected ones are found by near-duplicate matching within a SKU, not by format rules — 70% of SKUs with 3+ batches legitimately show more than one format. See [[project_batch_integrity_alerts]] and patch `2026-10-16e`. Related: [[ref_gxo_lot_batch_namespaces]], [[ref_trace_variance_attribution]].

**Blank→real corrections are OURS, not GXO's.** Yasin, 19 Oct 2026: where a SKU is set up correctly in Shopify, GXO's WMS **will not accept a receipt without a batch and expiry**. So a blank batch can only mean the lot requirement was not set at the time — and a later blank→real correction is us asking them to backfill after we added the flag. Exclude them from any GXO error framing entirely; they are not an error category, they are our own remediation. (604 of 622 blank-side corrections in a 180-day window.)

Evidence the rollout is working, on SKUs **currently** flagged lot-required: blank-batch share of receipt lines fell **6.3% (Jul) → 4.8% (Aug) → 4.1% (Sep) → 1.9% (Oct)**. Not zero, so either some SKUs were flagged very recently or enforcement is not absolute — worth a per-SKU check before claiming the control is watertight.

⚠ The Shopify metafield mirror is **overwritten hourly and keeps no history**, so you cannot date when a given SKU's lot flag was set. Answering "was this blank before or after we flagged it?" needs a change log added to the metafield sync first. See [[ref_shopify_lot_requirement_flag]].
