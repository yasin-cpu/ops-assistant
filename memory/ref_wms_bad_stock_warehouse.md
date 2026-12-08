---
name: ref_wms_bad_stock_warehouse
description: wms_stock.warehouse is the only reliable good/bad split — bad locations are not all BAZ-prefixed (HEALF, EXPIRE D, DAMAGE D, DISCONTINU)
metadata:
  type: reference
---

`wms_stock.warehouse` holds exactly two values from GXO's stock file: `Healf Good Stock`
(~29.6k rows, 7.7k SKUs, ~853k units, ~13.9k locations) and `Healf Bad Stock` (~891 rows,
859 SKUs, ~1,311 units, 6 locations), as of 25 Sep 2026. A location belongs to exactly one
warehouse — verified no location appears under both — so a flat bad-location list is
unambiguous.

The six bad-stock locations are `BAZ15 0101`, `HEALF`, `BAZ15 0107`, `EXPIRE D`, `DAMAGE D`,
`DISCONTINU`. Only two are BAZ-prefixed, so any BAZ-prefix heuristic silently misses ~45% of
bad-stock units — including the `HEALF` location (460 units), which reads like a warehouse
name but is a bad-stock bin. Always classify with `isBadStock(row)` on the warehouse field
(`lib/stock/locationConfig.ts`), never on the location string.

Related: [[ref_stock_pockets_and_hold_overlap]], [[ref_copack_location_split]],
[[project_inbound_portal]].
