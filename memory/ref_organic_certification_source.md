---
name: ref-organic-certification-source
description: Organic certification = Shopify custom.organic metafield (primary, hourly) + relab_labels.organic (corroboration); is_organic is empty and "organic" TAGS are brand names
metadata:
  type: reference
---

**CORRECTED 23 Sep 2026.** The primary source is the **Shopify `custom.organic` variant metafield**, mirrored hourly into `shopify_variant_metafields.organic` by `/api/cron/sync-shopify-metafields` (namespace "custom", key "organic"). Free text: **461 SKUs 'Y'**, 756 'No', 13,931 null. It is LIVE (hourly) and finds ~10x what the label table does — over 90d, 428 organic complaints across 157 SKUs vs 46 across 32. An earlier version of this note said to use relab_labels alone; that was wrong, because "Shopify has no organic field" was over-generalised from the TAGS finding below. Tags are not a source; the METAFIELD is.

Match SKUs **case-insensitively** — the metafield sync upper-cases its key but 73 of its rows are not upper-case, so upper-keying both sides matches strictly more than either raw or uppercased matching.

**`relab_labels.organic` stays as corroboration**, because it covers SKUs the metafield leaves blank. Real boolean: 278 true / 4,796 false / 338 null of 5,412 rows (94% populated). Keyed on `tsku_code`, which **is** the warehouse SKU — 3,152 of 5,412 match `wms_stock.sku`, while `lsku_code` matches **zero**. One label row per TSKU and zero organic conflicts, so no precedence rule is needed.

The two sources DISAGREE on 160 SKUs: 157 Shopify-yes/label-no, and only 3 the other way (Celtic Oysters, a fish oil, a magnesium — products that plausibly cannot be organic-certified at all, so the LABEL TABLE looks like the wrong side there). Treat a SKU as organic when EITHER says so and **flag the conflict** rather than picking a winner in code — in an audit context a conflicting certification claim is itself the finding.

Two traps:
- `shopify_products.is_organic` is populated on **0 rows** — dead, like `is_cosmetic`. See [[ref-shopify-lot-requirement-flag]].
- **TAGS are not a certification field.** An exact `Organic` tag exists on just 13 products; `tags ilike '%organic%'` matches 144 SKUs but **essentially every hit is a brand name** — Alteya Organics, MaryRuth Organics, The Organic Pharmacy, Organic Olivia, Georganics. Using tags would certify the wrong products, which in an audit context is worse than having no flag.

Certification is a documented fact, not an inferable product property, so **do not** ask an LLM to infer it — unlike shelf life, where nothing deterministic existed.

The requires-relabel universe is separate: `relab_products_to_send` (940 SKUs), the mirror of the GXO "Products to Send" Google Sheet synced hourly by `/api/cron/sync-relab-products`, and the same source `detectMissedRelabelling` uses. Related: [[project-healf-relabelling]], [[project-trace-dashboard]].

SHIPPED 23 Sep 2026 (main, 3e30676): **VoC → "Organic" tab** — `/mispicks?tab=organic`, built on this source. `lib/complaints/organicComplaints.ts` + `app/api/admin/complaints/organic/route.ts` + `components/complaints/ComplaintsOrganic.tsx`.
- Unions BOTH SKU attributions — `gorgias_complaints.sku` (spine) and `qc_complaint_skus.sku` (classifier, several per ticket). Over 90d: spine alone 43 organic complaints, qc alone 22, **union 47 across 33 certified SKUs**; 365d = 323 across 100 SKUs. Neither source is redundant, so don't "simplify" it to one.
- **Coverage caveat that must stay visible: only ~38% of SKU-attributed complaints have a relab_labels row at all** (2,488 judged / 4,063 unknown of 6,551 in 90d). A complaint SKU absent from relab_labels is UNKNOWN, not "not organic" — verified the unmatched SKUs (HEALFZK-F-05, WHOOP-PK-O, AARK-K-S…) ARE in wms_stock, so it's a label-table gap, not a namespace mismatch. The tab states this; a short list would otherwise read as a clean bill of health.
- `product_name` VARIES per ticket for one SKU (and is sometimes null) — group by SKU alone and take the most recent non-null, else one SKU splits into several rows.
- Status column prefers `gorgias_contacts` and stamps the daily mirror watermark — see [[ref-complaints-order-number-split]] for both findings.
