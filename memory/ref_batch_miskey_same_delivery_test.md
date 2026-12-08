---
name: ref_batch_miskey_same_delivery_test
description: "A mis-keyed batch is only detectable by SAME-DELIVERY overlap, never by code shape — sequential supplier batches made 60% of shape-based findings false"
metadata:
  type: reference
---

**Never judge a suspected mis-keyed batch by the shape of the code.** Many suppliers number batches sequentially, so two genuinely different production lots differ by one digit.

Yasin, 19 Oct 2026: *"thorne seems quiet off, it may be that their batch numbers are just sequential?"* They are. **98% of Thorne batches are 6-digit numerics and 37% of adjacent pairs on a SKU are within 10 of each other** — `THRN-MG-CTM-90C` holds 416839, 416840 and 416841. A one-digit-substitution rule reads those as typos.

Tested every open suspect against whether both codes ever arrived together:

| Verdict | Count | Share |
|---|---|---|
| Different deliveries — both real batches | 129 | **60%** |
| Same delivery — consistent with a mis-key | 49 | 23% |
| Unmatched (case-normalisation artefact) | 38 | 18% |

**THE TEST: a mis-key is ONE delivery booked under the wrong code, so both values appear against the same receipt date or the same PO.** Two codes received on separate deliveries are two real batches however alike they look. `batch_integrity_scan` now carries `array_agg(distinct received_date)` and `array_agg(distinct po_number)` per (sku, batch) and requires `a.dates && b.dates or a.pos && b.pos`.

Filter it inside the `distinct on` CTE, not after — otherwise a heavier different-delivery pair outranks a valid same-delivery one and the finding is lost when the filter runs later.

Related: [[ref_gxo_batch_code_error_rate]], [[project_batch_integrity_alerts]], patch `2026-10-16e`.
