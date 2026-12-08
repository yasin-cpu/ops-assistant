---
name: ref-short-dated-flag-kinds
description: Stock Anomalies "short-dated received" = booked in with < 6 months (183d) of life (Yasin's rule, 23 Oct 2026); likely GXO mis-keys labelled separately
metadata:
  type: reference
---

`/stock-anomalies` → "Short-dated received" (`detectShortDated`, lib/anomalies/detectors.ts). **Yasin's rule (23 Oct 2026): only stock booked in with less than 6 months of shelf life** (`SHORT_LIFE_DAYS = 183`). One flag per (SKU, batch) of good stock; life at receipt = expiry − received date, taken from `trace_inbound` for that batch/plate, plate date ([[ref_gxo_lpn_encodes_receipt_date]]) only as fallback because shelf plates can be re-plates.

**Why:** the previous relative rule (newest plate 30d+ shorter than oldest) raised 157 flags, 49 of them only because the older lot had a placeholder 2050 expiry, and called PS-EG-B-6's 245-day receipt "short".

**Kinds:** `supplier_short` vs `likely_miskey` (a look-alike of a longer-dated batch the SKU has — `lib/lots/miskey.ts`, same tiers as `batch_integrity_scan`; single-char substitutions only on the same delivery, [[ref_batch_miskey_same_delivery_test]]). Mis-keys don't count toward "repeated short-date supplier".

**How to apply:** a mis-key on a batch booked in with MORE than 6 months (e.g. PS-EG-B-6 "320444" = 3204442) won't show here any more; it belongs to /trace batch integrity, whose scan only emits codes first seen in the last 30 days. The notification bell's short-dated alert is a different detector (`lib/lots/shortDatedBulk.ts`).
