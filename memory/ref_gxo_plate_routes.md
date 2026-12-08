---
name: ref-gxo-plate-routes
description: GXO licence plates keep their number through COPACK; daily stock file (Snowflake, from 6 Jul 2026) gives each plate's route — receipt-only COPACK stops aren't proof; batch codes get reused by later deliveries
metadata:
  type: reference
---

`relab_plate_routes` (cron `/api/cron/plate-routes`, 17:20 UTC) = per GXO plate, from Snowflake STOCK_ON_HAND_WITH_LOT_EXPIRY_GXO_REPORT (history starts 2026-07-06): first seen / first location / ever COPACK / ever COPACK work (mezzanine or returns).

- **Plates keep their number through COPACK** (THRN-CPSR-60 batch 416378: 25/25 plates COPACK → bulk, same plate). This contradicts the older belief that GXO re-plates on return to bulk — treat the plate as continuous.
- **Receipt-only COPACK stops are not proof of relabelling** (16 Oct: 5,703 of 9,738 COPACK plates were only ever seen at receipt). Only mezzanine/returns = work observed. The COPACK ledger (relab_copack_history) logs receipt stops too.
- **Batch codes are reused by later deliveries** (MMT-MLT 0391A6A relabelled by 1 Sep; plates received 21 Sep went straight to bulk; THRN-CPSR-60 416377 arrived in 4 deliveries Jul–Aug, none via COPACK). A batch-level relabelling record must not cover plates received >3 days after the batch's last relabel COMPLETION (HALO/QC sheet) — never use COPACK presence (last_seen_at) as a relabel date: a newer delivery sitting there makes everything look covered.
- Plate date (LPN L+YY+DDD) = receipt date — the independent evidence for "later delivery".
- Big "COPACK not seen" concentrations (LMNT-*, BH-*) may mean brands that sometimes arrive UK-labelled — asked Yasin 16 Oct, unanswered.

Related: [[project-halo-feed]], [[ref-gxo-lpn-encodes-receipt-date]], [[project-missed-relabelling-detector]].
