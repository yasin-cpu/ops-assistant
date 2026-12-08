---
name: ref-gxo-stock-file-runid-resend
description: "GXO re-sends a stock snapshot under a new RUN_ID when they correct it — aggregate across runs and that day's stock doubles"
metadata: 
  node_type: memory
  type: reference
  originSessionId: b0215fb8-4502-46bb-8846-f117756a4808
  modified: 2026-09-08T10:52:31.412Z
---

`HEALF.HEALF_BI.STOCK_ON_HAND_WITH_LOT_EXPIRY_GXO_REPORT` can hold **more than
one `RUN_ID` for the same `SOURCE_EMAIL_DATE`**. 2026-09-03 arrived twice
(loaded 03 Sep 00:57 and 04 Sep 06:00, 885,087 vs 849,864 units). Within a
single run, `(sku, lot, location, warehouse)` is unique — the duplication is
strictly across runs.

**Why:** any `sum(qty_available)` grouped by date silently doubles a re-sent
day. In a FEFO or stock-presence check that invents stock that was never there,
which is the dangerous direction — it manufactures accusations against GXO
([[project-fefo-snapshot-proof]]).

**How to apply:** filter to the **latest-loaded run per snapshot date** before
aggregating (`qualify row_number() over (partition by date order by
max(load_timestamp) desc)`), as `lib/gxo/stockSnapshots.ts` does. When
re-syncing a day, **upsert then prune** rows carrying an older sync stamp —
never delete-then-insert, because a half-written day reads to downstream
detectors as "that batch wasn't in stock" rather than as a gap. Note loads lag:
the 4 Sep snapshot was loaded on the 7th, so "yesterday's file" may not exist
yet. Same family as [[ref-shopify-pfs-qty-doubling]] — replayed source rows
inflating a quantity.

## Deduping on SOURCE_EMAIL_DATE is NOT enough (learned the hard way, 22 Sep 2026)

**Up to 5 RUN_IDs can share a single `SOURCE_EMAIL_DATE`.** Picking `max(SOURCE_EMAIL_DATE)` per day therefore still aggregates every run for that day. It produced a fake 5x spike on THRN-C 416254 (4,607 → 23,035 units across "45 locations") that looked like a genuine data anomaly and was entirely self-inflicted.

Correct pattern — pick one RUN_ID per day, the latest, since a corrected snapshot arrives under a new RUN_ID:

```sql
with pick as (
  select to_date(SOURCE_EMAIL_DATE) d, max(RUN_ID) run_id
  from HEALF.HEALF_BI.STOCK_ON_HAND_WITH_LOT_EXPIRY_GXO_REPORT
  group by 1)
select ... from STOCK_ON_HAND... s join pick p on p.run_id = s.RUN_ID
```

Sanity check any per-day location query against a batch whose true quantity you already know.
