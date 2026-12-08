---
name: ref_gxo_dispatch_cutoffs
description: "GXO dispatch cut-offs (24h service = 12:00, Royal Mail 48h = 19:00); SLA is judged by ship DAY vs cut-off, not elapsed hours"
metadata:
  node_type: memory
  type: reference
  originSessionId: 8d2a7183-0f0b-4332-b07e-6dadb7a6cabc
  modified: 2026-10-15T10:46:34.500Z
---

Per Yasin (15 Oct 2026): the cut-off for 24h service is 12:00 (changed to 13:00 on 23 Oct 2026, see [[project-sla-tab-v5]]) and for Royal Mail 48h it's 19:00. An order GXO receives before the cut-off must ship that working day; after the cut-off, the next working day. GXO's DWOR "100% SLA" (outbound B2C only: 24h / 48h / international) is measured this way.

The /pipeline "GXO miss" grades on working hours elapsed against the carrier threshold, which over-flags. Re-graded on cut-offs on 15 Oct 2026, 33 of the 38 90-day GXO misses were on time. The 5 genuinely late were all FedEx Domestic 24h: 4 around the 31 Aug bank holiday and #H-2827076 on 16–18 Sep. The working-day calendar must skip UK bank holidays as well as weekends. gxo_seen_at often lands on the hour (e.g. 20:00) because it's the WMS upload time, not the arrival time (see [[project_wms_order_flow_flag]]). Related: [[project_healf_onsite_role]], [[project_splits_cause_taxonomy]].
