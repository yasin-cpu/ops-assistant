---
name: ref-posm-data-caveats
description: "POSM weekly stock data (posm_stock) caveats — Week Usage column is unreliable, 0 may mean \"not counted\", derive consumption from count deltas"
metadata: 
  node_type: memory
  type: reference
  originSessionId: 5ad0493d-a84f-4f06-a135-86bf3ff32d6a
---

`posm_stock` in [[project-inbound-portal]] is a weekly append-only snapshot of point-of-sale / packaging materials, keyed `(sku, count_date)`, sourced from the "Healf Weekly POSM Tracking" sheet (owner: Ben Idowu). ~20 SKUs, 53 weekly columns as of 19 Aug 2026, history from 2025-08-07.

Three caveats established by analysis on 19 Aug 2026:

**1. Don't trust the sheet's `Week Usage` column.** It disagrees badly with consumption measured from count deltas:
- Frag-S, Haz-L, Box-0: column says `0`/wk, actual burn ≈ 1187 / 1046 / 2538 per week
- H-Dunn: says 483/wk, actual ≈ 70 (7× overstated)
- Box-1: says 20530/wk, actual ≈ 13617 (51% overstated)

Suspected cause: it's a spreadsheet formula that drifted when new date columns were inserted at the left each week. Tell-tale — for Box-5, Bubble-1, H-Dunn, IB-Label and Pack-Slip, `week_usage` exactly equals that SKU's 2026-08-11 count. **Derive consumption from `count` deltas across `count_date` instead.**

**2. A `count` of 0 may mean "not counted this week", not "zero stock".** On 2026-08-18, 15 of 20 SKUs read exactly 0. Several are inconsistent with their own trend (IB-Label 1092→0 against an ~84/wk burn; H-Dunn 483→0 against ~45/wk), so those look uncounted. Pack-Slip's 24000→0 *is* consistent with its ~30k/wk burn, so that one is plausibly a real stockout. The parser deliberately distinguishes blank (skipped) from literal 0 (stored), so zeros in the table are literal zeros in the sheet.

**3. The `PO Receipts` column is parsed positionally but never stored.** It's blank in all files seen so far. Until it's populated and imported, replenishment can only be inferred from count increases, which conflates a delivery with a recount correction.

Parser lives in `lib/posm/parseCounts.ts` (pure) + `lib/posm/parseWorkbook.ts` (SheetJS adapter); accepts both the .xlsx workbook and the "New Counts" CSV export. Prefer the .xlsx — its date columns are Excel serials carrying exact years, whereas the CSV flattens older columns to "28-Jul" with no year.
