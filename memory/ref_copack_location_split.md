---
name: ref_copack_location_split
description: GXO split COPACK into 3 physical stages (receipt/mezzanine/return-to-stock); COPACKRET is relabelled stock going BACK to Good Stock, not customer returns; WMS strips dots
metadata: 
  node_type: memory
  type: reference
  originSessionId: d2929769-3df0-4ad0-8481-674b98f367e5
  modified: 2026-09-23T13:35:28.981Z
---

GXO split the single Copack location into three physical stages for traceability (announced by Russell White, 21 Sep 2026):
- **COPACK** — inbound receipt point (shown as `COP.ACK.` in emails)
- **COPACKMEZZ** — mezzanine, where the relabelling team works (`COP.ACK.ME.ZZ`)
- **COPACKRET** — return-TO-STOCK staging: relabelled stock going from Copack back into Good Stock / BA* racking (`COP.ACK.RE.T`). ⚠ NOT customer returns — Yasin, 25 Sep 2026: "COPACKRET is not a return location, this is used when we're sending stock from copack (relabelling location) to good stock". It sits INSIDE warehouse 'Healf Good Stock' (118 rows / 1,848 units), which is the tell: a customer-returns quarantine would not.

CRUX: **GXO's WMS strips the dots** — `COP.ACK.ME.ZZ` lands in `wms_stock.location` as raw `COPACKMEZZ` (no dots, no spaces). A plain `like 'COPACK%'` would still miss any dotted form, so all Copack matching is done on the **normalised** location (`regexp_replace(upper(location),'[^A-Z0-9]','','g')`) — in the DB fn `maintain_copack_first_seen()` and in `lib/wms/locationStaleness.ts` (`normLoc` / `copackStageOf`). Bucketing: `=COPACK`→receipt, `COPACKME*`→mezzanine, `COPACKRE*`→returns.

Each stage has its own dwell thresholds (amber/red days), in `COPACK_STAGES`. These are temp transit locations flagged stale fast (Yasin, 23 Sep 2026): receipt/staging 1/1, mezzanine 3/3, returns 1/1 — red==amber so anything past the amber day is red (no amber band). ("staging" = the COPACK receipt tab.) Surfaced as the COPACK / MEZZANINE / RETURNS tabs of `/holding-locations` (see [[project_missed_relabelling_detector]] for the relabelling flow). first_seen clock is per-(sku,location,lot) so the mezzanine timer starts on ARRIVAL at the mezzanine, not at original Copack receipt — correct "days at this location" semantics.

The old standalone `/copack-staleness` page is retired → redirects to `/holding-locations?tab=COPACK`.
