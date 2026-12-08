---
name: ref-item-dims-implausible-cartons
description: "GXO item master often has case dims in mm keyed as cm; lib/dims DQ no longer checks case level; use public.dims_plausible() before trusting case volume"
metadata:
  type: reference
---

item_dims comes from GXO's item-master file (manual upload ~monthly; upsert on (warehouse, sku) overwrites EVERY column). On 20 Oct 2026, 48 rows described an impossible carton — a side over 2 m or lighter than air (< 0.0012 g/cm³) — almost all one dimension keyed ×10/×100 (mm as cm). JAC-PBVAN-9 (290×414×164 "cm") made Jacob read 74 pallets for 288 units.

- The June 2026 lib/dims DQ rewrite DROPPED all case-level checks ("nothing operational reads case dims") — no longer true: the inbound-forecast pallet estimate and the high-value size test read case_cube/case_qty. has_dq_issue=false on all these rows.
- `public.dims_plausible(w,d,h,cube,weight)` (patch 2026-10-20a) is the single rule; engine v2.6.4 + high_value_skus use it. Anything new that reads case or each volume should call it.
- Correcting our copy is undone by the next upload; the guard keeps consumers honest (UNSIZED) until GXO fixes its WMS. Jacob's 3 rows were corrected with known-bad-value guards. List for GXO: ~/ClaudeProjects/gxo-item-dims-to-correct-2026-10-20.csv.

Related: [[project-inbound-forecast-v2]]
