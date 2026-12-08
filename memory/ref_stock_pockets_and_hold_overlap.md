---
name: ref-stock-pockets-and-hold-overlap
description: wms_stock is the whole warehouse position; inventory_holds and awaiting_putaway are slices of it, not extra stock — and the quarantine lot filter is currently a no-op
metadata:
  type: reference
---

`wms_stock` is the COMPLETE GXO position. The two files that look like separate
pockets are the same units seen again, verified 18 Sep 2026:

- **`inventory_holds` == `wms_stock` rows with a non-null `lot_status`.** Row-for-row
  identical at SKU level (MMT-CTP-15 1,320 = 1,320, IM8-DUE-30TSP-VP 216 = 216, …).
- **`awaiting_putaway` == `wms_stock` rows at location `R`.** (BLKB-GS+NF-5X900ML: 40 = 40.)
  Not every putaway row has landed in wms yet, so it can run slightly ahead.

Adding either file on top of wms_stock double-counts. Slice wms_stock instead:
bad-stock warehouse → flagged lot → COPACK / R / HEALF location → sellable. That's
what [[project-delisted-stock-actions]] does.

**Live gap worth fixing separately:** `EXCLUDE_LOT = /quarantine|damaged|hold|block/i`
in `/api/stock`, `getTotalStockValue` and `expiryRiskFeed` matches nothing — the actual
`lot_status` values in the data are `Q` and `4`, not words. So ~2,400 held units
(~£?) currently count as sellable everywhere the "exclude quarantine lots" rule is
claimed to apply. The bad-stock *warehouse* exclusion does work; only the lot-status
one is dead.
