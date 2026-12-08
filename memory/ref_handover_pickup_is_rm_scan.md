---
name: ref_handover_pickup_is_rm_scan
description: "OTIF Handover stage: DATE_TIME_PICK_UP is the carrier's first network scan (RM overnight hub), NOT GXO's dock handover — can't attribute GXO vs RM"
metadata:
  node_type: memory
  type: reference
  originSessionId: 93eac772-17b8-4c0c-be9e-3ea5679b3abd
  modified: 2026-11-04T12:24:54.757Z
---

ThoughtSpot "Logistics v2.0" OTIF board, **Handover** stage = fulfilment→pickup within 12h, on `HEALF.HEALF_BI.LOGISTICS_KPI_MODEL` (`LAG_SLA_MET`; `DATE_TIME_FULFILLMENT`→`DATE_TIME_PICK_UP`). The board groups weekdays; exact tooltip % hard to reproduce (opaque filter) but the day-shape reproduces.

**Key caveat (established 4 Nov 2026, validating GXO's Thu 29 Oct denial):** `DATE_TIME_PICK_UP` is the **carrier's first network scan, not GXO's dock handover**. Hour-of-day of pickups clusters at 01:00–02:00 (Royal Mail overnight hub sortation, ~10k scans/wk) and 20:00–21:00 — a 2am "pickup" is an RM depot scan, not a collection from GXO. So the metric measures GXO-fulfilment → RM-first-scan and **cannot separate "GXO handed over late" from "RM scanned the consignment late."**

**Lesson — don't over-read a single hour-window.** First pass claimed Thu 29 Oct had a "half-size evening collection (~1,310 vs ~2,700, 19–21h)"; this was an artefact — scans move between the evening and overnight clusters. Proper tests: (1) net flow fulfilled-vs-collected per day (Thu collected 6,127 vs 6,442 fulfilled, ~5% gap — NOT short); (2) same-weekday context (Thu 29 = 59.7% within-12h vs other Thursdays 77–93% — genuinely low, so the metric dipped, but); (3) breach severity (Thu misses were ~30% in 12–24h = caught next overnight scan, no >48h tail). Conclusion: data does NOT validate a GXO collection failure; dip is consistent with RM scan-timing. To actually adjudicate you need GXO's despatch-manifest-closed (dock-out) time or RM's collection manifest — neither is in the feed. Related: [[ref_gxo_dispatch_cutoffs]], [[project_sla_tab_v5]].
