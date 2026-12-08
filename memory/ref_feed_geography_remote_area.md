---
name: ref_feed_geography_remote_area
description: No delivery postcode in any feed; RM remote-area flag = Highlands & Islands + NI; NDD there is a 2-day service
metadata:
  node_type: memory
  type: reference
  originSessionId: 93eac772-17b8-4c0c-be9e-3ea5679b3abd
  modified: 2026-11-03T16:26:10.400Z
---

Checking regional delivery coverage (NI / Highlands / Scotland etc.): **no delivery postcode exists in Snowflake HEALF_BI or the portal's structured feeds** (postcodes only appear inside complaint-redaction regexes). The only geographic lever on `LOGISTICS_KPI_MODEL` is `IS_REMOTE_AREA` / `IS_REMOTE_AREA_RM24` / `IS_REMOTE_AREA_RM48` — Royal Mail's remote-area zone, which ≈ **Highlands & Islands + Northern Ireland** (~2% of GB orders). Cannot split NI from Highlands, nor isolate Scotland *mainland* (Glasgow/Edinburgh/Aberdeen are NOT flagged remote — they sit in mainland and get true next-day). `DAILY_KPIS.REGION` is only country-level (United Kingdom / Europe). To cut by postcode you'd need Shopify raw (shopify_orders, 60-day window).

**NDD to remote (checked 3 Nov 2026, Aug–Nov window):** we DO sell/ship Next Day to NI + H&I (832 orders, all Royal Mail) but it is **not true next-day there** — `CARRIER_PROMISED_WORKING_DAYS` is set to 2 (or 3), actual median transit ~1.7d. SLA is rebased to the 2-day promise so it still reads ~98% met. Mainland NDD: promise 1.3d, median transit 0.7d, 97.4% met. So NDD = effectively 2-day to NI/Highlands, genuine next-day to Scottish mainland. Possible CX point: sold as "Next Working Day" to those areas but delivered in ~2. Related: [[ref_gxo_dispatch_cutoffs]], [[project_sla_tab_v5]].
