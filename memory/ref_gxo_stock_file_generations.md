---
name: ref_gxo_stock_file_generations
description: "Two GXO stock-file reports: 'w Lot and Expiry' (batched) starts 2026-04-17; before that only the plain file (no batch), and GXO cannot backfill it"
metadata:
  type: reference
---

GXO sends **two different stock-file reports**, and picking the wrong one silently destroys batch granularity:

| Report | Batch/expiry columns | Cadence | Available from |
|---|---|---|---|
| `Healf Stock File w Lot and Expiry` | **yes** (~9,300 batched rows/day) | hourly | **2026-04-17** |
| `Healf Stock File` | **no** — positions only | daily ~04:01 | earlier |

**2026-04-17 is a hard floor**, confirmed two ways: it is the oldest "w Lot and Expiry" email, and the first `trace_batch_positions` snapshot with any non-blank batch. Yasin, 25 Sep 2026: GXO **cannot** provide a historical backfill of the lot/expiry file. So for any date before 17 Apr 2026 the plain file is the only source and positions land with `batch = ''`. That is a permanent limit on batch-grain history, not a bug to re-investigate.

Gmail matching: `subject:"Healf Stock File"` also matches the lot/expiry one (substring), so the plain file needs `-subject:Expiry`. The 2025 backfill correctly used the plain file (`positions_only: true`, `pairs: 0` — expected, not a failure).

⚠ **The plain file carries a 20.2M phantom.** As of 25 Sep 2026 it still reports `WTHN-FF90` at **20,230,601** (the date 2023-06-01 mis-keyed as a quantity) while the lot/expiry file, `wms_stock` and GXO's own ledger all say 5. A snapshot loaded from the plain file totals ~21.2M units instead of ~0.96M. Any pre-April load needs that row guarded or the whole window is junk. See [[ref_trace_baseline_is_wms_position]], [[ref_trace_stock_file_is_midday]], [[project_trace_dashboard]].

**Snowflake has the lot/expiry file too, but only from 2026-07-06.** `HEALF.HEALF_BI.STOCK_ON_HAND_WITH_LOT_EXPIRY_GXO_REPORT` — columns WAREHOUSE_DESCRIPTION, CLIENT_ITEM_NUMBER, LOCATION, AISLE, LOT, BATCH, LOT_STATUS_CODE, LOT_EXPIRATION_DATE, QUANTITY_ON_HAND, QTY_AVAILABLE, RUN_ID, LOAD_TIMESTAMP, SOURCE_EMAIL_DATE. As of 25 Sep 2026: **69 distinct days, 2026-07-06 → 2026-09-24**, ~27k rows/day, 2.53M rows total, with 7 small gaps (after 07-06 +4, 07-15 +2, 07-26 +3, 08-07 +4, 08-28 +2, 09-04 +2, 09-06 +2). Anything before 6 Jul 2026 must come from Gmail.

⚠ **RUN_ID trap applies:** 6 of those days carry more than one RUN_ID. Dedupe on `max(RUN_ID)` per `SOURCE_EMAIL_DATE::date` — aggregating across runs double-counts that day's stock. See [[ref_gxo_stock_file_runid_resend]].

Query it with `snowflake-sdk` + key-pair auth: creds in `.env.local` (`SNOWFLAKE_*`, key at `SNOWFLAKE_PRIVATE_KEY_PATH`), pattern in `scripts/snowflake-test.mjs`. A script must live INSIDE the repo or `snowflake-sdk` will not resolve.
