---
name: ref_trace_variance_attribution
description: 75% of /trace variance now has a named cause — batch re-key 46%, sample packs 18%, POSM 9%, ledger-only receipts 3%, unattributed 25%
metadata:
  type: reference
---

`trace_variance_attribution(p_from, p_to)` splits total variance by cause. From the 2026-05-17 count, batch-level |variance| **558,803**:

| Cause | Units | % |
|---|---|---|
| Batch re-key (lot correction) | 256,484 | 45.9 |
| POSM / packaging consumption | 49,814 | 8.9 |
| Sample packs | 97,780 | 17.5 |
| Receipts only in the GXO IQ ledger | 14,264 | 2.6 |
| **Unattributed** | **140,461** | **25.1** |

**Method caveat:** each bucket is the *reduction in |variance|* from removing one cause, by **successive exclusion**. Not independent; the order is load-bearing. They sum to the total by construction — a property of the method, not proof of completeness.

Exposed on /trace behind an explicit **"Explain"** button, never on page load: it runs one uncapped 200k-row reconcile, ~23s against the route's 60s ceiling. Capping the row limit would be faster and **wrong** — a truncated reconcile gives wrong totals. (First cut called `trace_reconcile` four times, 30s; one pass suffices because variance is linear — SKU variance is the sum of batch variances, and the POSM/sample exclusions are row filters on the aggregate.)

**Next target:** the 140,461 unattributed is mostly negative. Consumables that are NOT in `posm_stock` or `trace_sku_exclusions` look like the biggest win — `PACK-SLIP` alone is −42,000, plus `BOX-0`, `IB-LABEL`, and the `SP-` sample packs. Ruled out: stock moving warehouse (`Healf Bad Stock` holds only 3,887 units).

See [[ref_gxo_ledger_iq_transactions]], [[ref_trace_batch_rekey_variance]], [[ref_trace_reconcile_window_snapping]].
