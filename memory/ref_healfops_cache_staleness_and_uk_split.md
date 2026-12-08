---
name: ref_healfops_cache_staleness_and_uk_split
description: "Two traps that made Receipt variances show fake HealfOps shortages — stale cache on Complete POs, and UK=0/EU=0 unsplit receipts; fixed 8 Dec 2026"
metadata:
  node_type: memory
  type: reference
  originSessionId: 674908d4-75f7-4a00-b05d-6d46c0225b69
  modified: 2026-12-08T13:33:29.284Z
---

Before 8 Dec 2026, ~90% of "GXO received, HealfOps shows 0" on /trace → Receipt variances was the portal, not HealfOps (11,565 → 2,623 variance rows after the fixes).

1. **Stale cache.** The rolling sync only sweeps In-Progress POs (≤92 days old), and the booking trigger refreshes once, at booking RECEIVED. A PO that went Complete on check-in kept its old "0 received" (PO-56071: synced 11 Jun, Complete in full upstream). Fix: the `gxo-receipt-sweep` cron (every 2h) queues POs GXO received since their last sync into `healfops_po_refresh_queue`. `scripts/backfill-healfops-receipts.ts` does a one-off all-status catch-up.
2. **Unsplit UK receipts.** Jan–May 2026 lines arrived as receivedQty>0 with UK 0 and EU 0. `coalesce(received_uk_qty, received_qty)` reads those as 0 (922 lines / 47,874 units / 77 POs, e.g. PO-100185 THRN-C 1,320). The sync now stores UK as NULL in that case (`lib/healfops/receivedSplit.ts`).

**HealfOps API limits:** `limit` must be 3–25; createdAtStart is rejected before about Jan 2026; timestamps must end in 'Z'.

**GXO ↔ HealfOps PO ids:** GXO's UK-… is HealfOps' PO-… (same PO, said by Yasin). Keep H- and -C-n; PROMIX is stored unprefixed. Use `gxoPoIdCandidates`, never `poKey` (which drops H-).

**How to apply:** when a HealfOps-vs-GXO gap appears, check `healfops_pos.synced_at` and the raw UK/EU split before blaming HealfOps or GXO. See [[ref_receipt_variances_gxo_vs_healfops]], [[ref_healfops_receipt_data]], [[ref_healfops_double_receipt_repush]].
