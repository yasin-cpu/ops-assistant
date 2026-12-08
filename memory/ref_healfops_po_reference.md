---
name: ref-healfops-po-reference
description: "healfops_pos has no PO reference column — the primary key `id` IS the human-readable PO ref (e.g. PO-112012); raw->>'reference' is null on every row."
metadata: 
  node_type: memory
  type: reference
  originSessionId: 1f74c2b4-7460-4886-b44f-ccb60a052afb
  modified: 2026-09-07T13:08:14.732Z
---

In `healfops_pos` (see [[project-inbound-portal]]), **`id` is itself the human-readable PO reference** — values look like `PO-112012`, `PO-100566-C-1` (the `-C-n` suffix marks child POs). Use `id` directly whenever a display/export needs a "PO ref"; do not go looking for a separate column.

**The trap:** `app/api/purchase-orders-cached/route.ts` extracts `reference` out of the `raw` jsonb blob and a comment there says reference "lives inside raw", which reads as though `raw->>'reference'` is the real ref. It is **null on all 10,478 rows** — the key does not exist in `raw` at all (verified 7 Sep 2026 via `jsonb_object_keys`; the closest keys are `id`, `asn`, `trackingNo`). So `raw->>'reference'` silently yields nulls rather than erroring — the same "silent absence" class the repo's CLAUDE.md warns about.

Confirmed while adding the `po_ref` column to the relabelling inbound-forecast export ([[project-relabelling-inbound-forecast]]).
