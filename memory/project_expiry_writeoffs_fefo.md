---
name: project-expiry-writeoffs-fefo
description: "/stock/expiry-writeoffs — expiry losses attributed to FEFO from daily stock-file disappearances, not reason codes (built 4 Nov 2026)"
metadata:
  node_type: memory
  type: project
  originSessionId: 78227e77-86b7-4d73-b1aa-d3ef73b27874
  modified: 2026-11-04T17:23:04.626Z
---

Inbound-portal tab **Stock → Expiry Write-offs** (`/stock/expiry-writeoffs`), built 4 Nov 2026. Answers "how much of what we lose to expiry is because FEFO wasn't followed?"

**Method (Yasin's rule):** a batch whose Good Stock disappears from `gxo_stock_snapshots` in one step, within its pull threshold of expiry, and never comes back = pulled/adjusted off for expiry. Threshold = Shopify variant metafield `custom.expiry_threshold` (mirrored hourly into `shopify_variant_metafields.expiry_threshold`), else 30 days. Verdict per batch, same test as `fefo_replen_pairs`: fefo_breach (longer-dated batch replenished into pick while this sat in bulk in date) / fefo_exposure (longer-dated batch being picked, replen pre-dates the files) / not_fefo.

**Why:** GXO reason codes are keyed loosely; the same expiry pull lands as 791 Client Request, 794 Expired, 774 Disposal or no code. "Disposal as per client" can itself be an expiry pull. Codes are listed per event, never used to classify.

**How to apply:** nightly cron 17:40 UTC → `expiry_writeoff_runs` (`complete` flag) + `expiry_writeoff_events`. Logic in `lib/stock/expiryWriteoffsBuild.ts`; view maths in `lib/stock/expiryWriteoffs.ts`. Only reaches back to 6 Jul 2026 (first stock file), so the Jul 2025–Mar 2026 adjustment export can't be attributed this way. Breaches are a floor.

Baseline, run 1 (files 6 Jul–4 Nov 2026), per-SKU threshold: 322 batches / 19,594 units / £142.8k gone near expiry. FEFO breach 3,270 units (17%), exposure 1,161 (6%), not FEFO 15,163 (77%). On 4 Nov `expiry_threshold` was set on only ~1 SKU, so nearly everything uses the 30-day default.

Related: [[project-fefo-snapshot-proof]], [[ref-trace-stock-file-is-midday]], [[ref-gxo-ledger-missing-fields]], [[ref-wms-bad-stock-warehouse]]
