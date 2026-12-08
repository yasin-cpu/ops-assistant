---
name: ref_healfops_double_receipt_repush
description: "Re-pushing GXO receipt API packets to HealfOps double-counts receipts (PO-113244, 3 Dec 2026); detect as HealfOps received = 2x GXO receipt file"
metadata:
  node_type: memory
  type: reference
  originSessionId: 674908d4-75f7-4a00-b05d-6d46c0225b69
  modified: 2026-12-08T11:44:45.656Z
---

HealfOps receipts are **cumulative and additive**: re-sending a receipt packet adds the units again, it does not overwrite. On 3 Dec 2026 ~08:31 UTC receipts were re-pushed to fix check-in differences, and **PO-113244** (Thorne, GXO 49302958) went from ~13.6k to 24.7k received: 48 lines exactly 2x the GXO file. **PO-11754** (Hatch, GXO 49255132) was re-pushed 2 minutes later (08:33), same pattern.

**Detection:** in `trace_receipt_variances` output (verdict `gxo_file_short`), flag lines where `healfops_received = 2 × gxo_file_units` (±1). The re-push also shows as a lone late entry in `raw.checkInTimestamps` / `lastCheckInAt` after putaway. On 8 Dec 2026: 241 HealfOps-over-GXO lines / 30,290 units; 70 exactly doubled (9,648), 87 near-doubled (11,823).

**Caveat:** HealfOps > GXO file can also be a missing GXO email day ([[ref_gxo_receipt_email_skips]]) or today's receipts not yet in the nightly file, so check recency before calling a double.

**How to apply:** never fix a check-in gap by re-pushing receipts; the correction has to be a negative adjustment in HealfOps. See [[ref_receipt_variances_gxo_vs_healfops]], [[ref_healfops_receipt_data]].
