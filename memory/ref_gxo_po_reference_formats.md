---
name: ref_gxo_po_reference_formats
description: po_lines.po_reference uses GXO's own shapes — fold through poKey, never match HealfOps ids directly
metadata:
  type: reference
---

`po_lines.po_reference` (GXO's open-PO report) arrives in GXO's own formats —
`ACT-UK-06909`, `38T-UK-09733`, `SAP-UK-8703279-C-1`, `NN-PO-100732`, sometimes
bare `PO-100732`. An equality match against a HealfOps PO id finds **nothing**,
silently: the query succeeds and returns zero rows, which reads as "GXO has no
open line for this PO" when in fact the PO is sitting right there.

**Why:** cost a wrong verdict while building the Shortages tab — every
"still owed by GXO" check came back empty until the format was spotted.

**How to apply:** fold both sides through `poKey()` in `lib/healfops/poKey.ts`
(strips a `-C-n`/`-B-n` child suffix, then takes the trailing digit group). It
is tested and load-bearing. PostgREST cannot match on a normalised column, so
query with `or(po_reference.ilike.*<digits>)` and fold client-side — then drop
rows whose folded key is not one you asked for, since an ilike on a number also
catches longer numbers containing it. Related: [[project_shortage_resolver]],
[[ref_healfops_po_reference]].
