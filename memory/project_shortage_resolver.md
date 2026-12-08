---
name: project_shortage_resolver
description: Lookup "Shortages" tab — resolves where missing PO units went; shadow adjudication still pending
metadata:
  type: project
---

Shortages tab inside Lookup's receipt investigator (`/isf-search?receipts=PO-…`),
built 11 Nov 2026. Answers the question the #gxo-inbound Slack channel puts to
Ibrahim all day: "PO-X is short N units of SKU Y — where are they?" Causes it
names: booked to another PO, booked as another SKU, awaiting putaway, still
owed by GXO, not set up at GXO, nothing-explains-it.

`lib/isf/profile/shortages.ts` + `components/isf/Shortages.tsx` +
`/api/isf-search/shortages`. Reads the receipt investigator's own result so
the two tabs can never disagree, and adds the three feeds it does not touch:
`po_lines`, `xref_items`, `awaiting_putaway`.

**Why:** the only existing shortage tool was `lib/healfops/shortageReasonAI.ts`
on /purchase-orders, which asks an LLM to guess from HealfOps quantities alone —
it cannot see ISF, putaway, GXO receipts or other POs. Yasin's framing: the
shortage is real at face value, the job is attributing it, not reconciling
systems.

**How to apply:** the agreed next phase is shadow adjudication — Ibrahim judges
~50 lines and precision is measured per cause before anyone trusts a tag. Do
not add autofill or auto-reallocation before that. Deliberately cut from v1:
deterministic wrong-SKU detection (needs ASN / packing-list data — check
whether HealfOps exposes shipment-notice quantities, which nothing in the repo
currently persists). Related: [[ref_gxo_po_reference_formats]],
[[ref_healfops_receipt_data]], [[ref_batch_miskey_same_delivery_test]].
