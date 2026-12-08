---
name: ref-dim-skus-case-sensitive-key
description: dim_skus.sku is a case-sensitive PK fed by a raw-sku upsert, so one SKU can hold two rows and fan out any join on a normalised key
metadata:
  type: reference
---

In the Healf-Inbound Supabase project (`xmgmljwnprxeekpdxbfg`), `dim_skus.sku` is the PRIMARY KEY and Postgres primary keys are **case-sensitive**, so two spellings of one SKU are two legal rows. As of 30 Sep 2026 three such pairs exist, all Organifi:

`O-GLOW`/`O-Glow`, `O-IMMUNITY`/`O-Immunity`, `O-LIVER`/`O-Liver` — 10,467 rows for 10,464 distinct normalised keys. The paired rows are semantically identical (same product_name, supplier, cost_price, tier); only `first_sale_date` and `tier_assigned_at` differ.

**Why this keeps happening, and why deleting the duplicates does not fix it:** `dim_skus` is repopulated by an upsert (`refresh_dim_skus` in `supabase/migration.sql`) whose key set is `select sku from healfops_po_products union select sku from wms_stock`, on the RAW sku with `on conflict (sku)`. Both spellings are live in those sources today, so deleted rows are recreated on the next refresh. The durable master-data fix is normalising the key at ingest, or a case-insensitive unique index on `dim_skus` — both touch every consumer of dim_skus, so neither has been done.

**The trap:** any query that normalises the join key (`upper(btrim(sku))`) against dim_skus **without collapsing on it** fans out and silently doubles that SKU's numbers. This bit `sold_quality_report_qc` and `sold_quality_report`, whose `k` CTE normalised but did not collapse; fixed 30 Sep 2026 with `distinct on (upper(btrim(sku)))` plus a total ordering rule (prefer a row with a supplier, then a product_name, then the all-caps spelling, then sku alphabetically) — `supabase/patches/2026-09-30_sold_quality_report_sku_fanout.sql`.

So: when joining dim_skus on a normalised key, always collapse to one row per normalised key. When auditing a SKU-grain report, `count(*) vs count(distinct sku)` is a one-line check for this class of bug.

Related: [[ref-sku-supplier-lookup]], [[project-complaint-dashboard]], [[project-inbound-portal]]
