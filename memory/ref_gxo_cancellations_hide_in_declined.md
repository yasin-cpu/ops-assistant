---
name: ref_gxo_cancellations_hide_in_declined
description: inbound-portal SLA — a fully-cancelled GXO order also reads request_declined, so the declined and cancelled buckets overlap and a "cancelled and not declined" count is structurally 0
metadata:
  type: reference
---

On the /pipeline SLA tab, an order GXO cancels in full (every `pipeline.line_status`
= CANCELLED) comes back from Shopify as `fulfillment_status = 'request_declined'` too.
Checked 5 Nov 2026: 128 of 128 fully-cancelled orders present in `pipeline_sla_orders_mv`
were request_declined, without exception.

So any count written as `gxo_cancelled and not declined` returns **0** — which is what
`excluded_cancelled_count` had been showing while 173 whole orders and 557 part-cancelled
orders sat in the same 30-day window, folded invisibly into the 422 "declined" line.
Count cancellations on `gxo_cancelled` alone and say they overlap the declined number;
don't subtract one from the other.

Other things the pipeline file does not carry:
- **No cancellation timestamp.** A cancellation can only be dated by the day the order was
  *due to ship*, never the day it was cancelled.
- **No cancelling party.** `reason_code` and `hold_code` are null on every cancelled line.
  Healf logs its own asks in `cw_cancellation_requests` — 4 in 30 days against ~1,000
  cancelled orders — so these are overwhelmingly cancelled at GXO's or the shop's end, but
  that split is not provable from the feed.
- Part-cancelled orders (some lines cancelled, the rest shipped) are ~3x the whole-order
  cancellations and stay graded; the common mixes are CANCELLED+SHIPPED and BACKORDER+CANCELLED.

**The flag for "not a real product line" is `dim_skus.is_non_inventory`** — 56 SKUs:
samples (`SP-*`), gift-with-purchase (`*-GWP`), packaging (`BOX-*`, `PACK-SLIP`, `H-TAPE`,
`IB-LABEL`). Use it rather than a SKU prefix, join on the exact case-sensitive key (see
[[ref_dim_skus_case_sensitive_key]]), and treat a SKU missing from `dim_skus` as real
product so an unknown SKU can never quietly downgrade a line.

**Part-cancellations are mostly the free sample insert.** Of 555 part-cancelled orders
in the 30 days to 5 Nov 2026, **453 (82%) had nothing cancelled but `SP-` lines** —
`SP-LMNTWCB` ("LMNT Sample & Welcome Handbook") and `SP-MIXED` ("Healf Sample - Mixed"),
which ride along on almost every order (200k+ and 233k+ lines, cancelled 1.4% and 0.6% of
the time). The customer's actual products shipped. So the headline part-cancel number is
roughly 10x the count of orders where a real product line was killed — read it with the
SKUs, never on its own. Whole-order cancellations are the opposite: only 8 of 172 were
sample-only.

Related: [[project_sla_tab_v5]], [[ref_gxo_dispatch_cutoffs]]
