---
name: ref_gxo_ledger_iq_transactions
description: gxo_inventory_ledger 'IQ' is the PUTAWAY record (R -> bulk), not a second receipt feed; comparing it to the PO receipt proves GXO under-books receipts
metadata:
  type: reference
---

`gxo_inventory_ledger` has two transaction types:
- **`IA`** — 58,602 rows, adjustments. Reason-coded, already in the waterfall via `v_gxo_ledger_adjustments`.
- **`IQ`** — 101,173 rows, net **+758,069 units**. **Read by nothing.** `v_gxo_ledger_adjustments` filters to `IA`; `v_gxo_ledger_receipts` holds only 15 rows.

**IQ contains receipts `trace_inbound` is missing.** THRN-C batch 416254 on 2026-08-12: 8 ledger rows / 4,608 units (the eight bulk pallets) vs 1 row / 576 in `trace_inbound`. The 4,032 difference is that batch's positive variance to the unit.

**Do NOT merge IQ into inbound.** The feeds overlap with no shared key — the same THRN-C 132 units appear in both on 13 Aug, there are 11,642 exact (sku,date,qty) coincidences, and `trace_inbound.lot` never equals an IQ `document_number`. Measured: trace_inbound only = 567,471 |variance|; + IQ = 1,190,429 (2.1× worse); greatest-per-event = 745,242. 7,307 rows worsened vs 740 improved. **The ask for GXO is a shared receipt reference between the file and the ledger.**

IQ documents that net zero (2,858 of 5,712 docs, 63,434 rows) are internal moves/re-keys; the 2,854 non-zero docs are almost purely positive (+758,213 vs −144).

**Useful IA reason codes** (`gxo_reason_codes`): 771 "NS - Lot correction (=0 VAR)" — GXO's own name for the batch re-key, 4,181 rows ±51,885; 777 "SH - Stock Loss/Find"; 776 "SH - IA after CC/Investigation" (cycle count); 770 "NS - Inbound error" (+56,033); 888 "SH PI Deviation" (−20,227,717, the WTHN-FF90 write-off). Every code has `sign` NULL, so the view uses raw `qty`. 41,613 IA rows have a NULL reason_code.

This **corrects** the 17 Sep "unreceipted arrivals" conclusion: the stock was receipted, in a stream we don't read — our feed gap, not GXO capture failure. See [[ref_trace_variance_attribution]], [[ref_trace_batch_rekey_variance]].

## What an IQ row actually contains

Full payload — there is nothing else in it:
`SKU`, `UPC`, `EventDate` (timestamped to the second), `LotNumber`, `Reasoncode` (**always empty for IQ**), `WarehouseID` (always 97744), `TransactionID` (unique), `TransactionType`, `CustomAttributes` (**only ever** `DocumentNumber`), `TransactionQuantity`.

**No location, no PO/supplier reference, no expiry, no LPN.** `LotNumber` is a supplier batch (0 rows are LPNs) and is blank on 17% of rows.

`DocumentNumber` matches **nothing** anywhere in our data — tested against `trace_inbound.po_number / gxo_po_number / po_reference_2 / po_key / lot / location`, `r_receipts.lot`, and `healfops_pos.id`: **0 of 5,723 documents matched**. That is why IQ cannot be merged with the receipt file.

## Document shapes (the interpretation rule)

| Shape | Docs | Rows | Net units |
|---|---|---|---|
| net zero, one SKU | 792 | 3,042 | 0 |
| net zero, many SKUs (up to 46) | 2,066 | 60,392 | 0 |
| **all positive — receipt/putaway** | **2,857** | **37,608** | **+759,910** |
| all negative | 1 | 1 | −144 |
| mixed non-zero | 7 | 262 | +280 |

**The net-zero documents are LOCATION MOVES, not lot re-keys.** All 15,574 (document, SKU, lot) triples net exactly zero — the lot never changes. With no location field, a bulk→pick-face replenishment can only appear as −X and +X on the same SKU and lot. That is **62% of all IQ rows (63,434) telling us nothing we can use**, though harmlessly since they net to zero.

Do not confuse these with the batch re-key: that lives in the **IA** stream under reason **771 "NS - Lot correction (=0 VAR)"**. The two are separate phenomena.

Practical rule: **only all-positive IQ documents are inbound.** They carry the entire +759,910.

## CORRECTED: IQ is the PUTAWAY stage, not a rival receipt feed

`trace_inbound.location` only ever holds **`R`** or **`COPACK`** — it books goods *into receiving* against a PO. IQ moves them *out of R into bulk*. **Sequential stages of one flow.** That is why summing them double-counts (|variance| 567,471 → 1,190,429), why there are 11,642 exact (sku,date,qty) coincidences, and why neither is a superset. The reconciliation is right to use `trace_inbound` alone.

## The stock file can locate an IQ transaction (Yasin's idea — it works)

`HEALF.HEALF_BI.STOCK_ON_HAND_WITH_LOT_EXPIRY_GXO_REPORT`: 2.44M rows, 66 days from 2026-07-06, bin-level `LOCATION` (17,139 distinct), snapshotted **nightly (~23:56), not hourly**.

- THRN-C 416254: IQ putaway 8×576 on 12 Aug → 13 Aug snapshot = 8 BAZ locations at exactly 576.
- RIT-PREM-60 6112668: IQ 28×50 = 1,400 on 4 Sep → 16 BAJ locations summing to exactly 1,400.

Location prefixes: **R** = receiving, **BAJ/BAZ/BAX** = bulk, **BAH** = pick face.

**Method limits:** daily snapshot so a 24h window mixes all transactions (resolves for pallet-sized quantities, not small fast movers); 66 of 77 days covered; history starts 2026-07-06 but IQ starts 2026-02-16; and IQ lot values carry operator typos — `NBO1754`/`NOB1754`, `NBO1737`/`NB01737`, `NBO-1738`/`NBO1738` — so normalise before joining.

## The real defect: GXO under-books PO receipts

THRN-C 416254, full `trace_inbound` history, no window filter: **708 units** against PO UK-101740. Against **4,608 put away** and confirmed in the stock file. No other receipt for that batch exists anywhere.

**You cannot put away more than you received**, so that direction is the anomaly: **87 batches, 23,960 units** where putaway exceeds receipt (since 2026-02-16). The opposite direction (5,546 batches) has innocent explanations — shipped straight from R, IQ coverage starting February, replenishments in net-zero docs.

**The GXO ask is therefore NOT "give us a shared reference"** but "your PO receipt books fewer units than your own putaway record and your own stock file show — here are 87 batches". An internal inconsistency in their data, evidenced per PO.

## COPACK does not explain the 87 (checked 22 Sep 2026)

Relabelling stock does go COPACK → bulk, and that transfer is *within* Healf Good Stock (COPACK/COPACKMEZZ/COPACKRE T hold 12,713 units across 139 SKUs), so it nets to zero inside a document and the all-positive-document filter excludes it.

Verified against the stock file (the only namespace-safe source): of 83 flagged (sku, batch) pairs, **1 ever sat in COPACK** — and that one is THRN-C 416254, whose COPACK visit was **4–10 September, a month after the 12 August putaway**. Stock arrived → bulk in August; COPACK was a later detour. 86 of 87 fall inside the stock-file window, so residual uncertainty is 150 units.

**FIXED 22 Sep 2026** — both are now batch-joinable. `relab_copack_history` has `batch` + `batch_source` ('wms' from the wms_stock row, 'map' back-resolved, or 'ambiguous'/'unresolved'), 4,909 of 4,941 rows resolved (99.4%). `v_relab_qc_relabelled_batches` resolves sku and batch through `gxo_lot_batch_map` on read, 3,564 of 6,178 (57.7% — the rest never appear in the stock-on-hand report the map is built from). A local batch join now returns the same answer as the Snowflake route. **Always check `batch_source` before reading a null batch as "not in COPACK".** See [[ref_gxo_lot_batch_namespaces]], [[ref_gxo_stock_file_runid_resend]].
