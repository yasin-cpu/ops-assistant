---
name: project_pnl_module
description: "P&L module in inbound-portal — GXO fulfilment cost P&L absorbed into Supabase, drift-resilient parser, SKU allocation deferred"
metadata: 
  node_type: memory
  type: project
  originSessionId: e7d4fcfb-faab-4bee-8d76-c5dc1fcc5fe3
---

P&L module added to inbound-portal (see [[project_inbound_portal]]). Absorbs the monthly
GXO 3PL fulfilment cost P&L workbook (`~/Downloads/N. Healf P&L - <Month><Year>.xlsx`) —
a warehouse+carrier cost model (CPU/CPO, budget/forecast/flex), NOT a revenue P&L.

**Shape:** the workbook adds a `Monthly Summary <Mon>` + `<Mon> Costs` sheet each month
(~49→51 sheets). There are legacy full-name dupes (`June Costs`) alongside the canonical
abbreviated sheets (`Jun Costs`) — parser prefers the exact `<abbr> costs` name.

**Built (foundation, 28 Jul 2026):**
- Schema: `supabase/patches/2026-07-28_pnl_module.sql` — long/tidy facts
  (`pnl_monthly_values`/`pnl_weekly_values`, one row per period×scenario×line×basis with
  source lineage), dims (`pnl_line_items`/`pnl_line_item_aliases`/`pnl_cost_pools`/`pnl_scenarios`),
  validation + unmapped queues, `sku_allocation_*` tables. Applied to Supabase project
  `xmgmljwnprxeekpdxbfg` (Healf-Inbound). Variances/CPU/CPO are CALCULATED, never stored.
- Parser `lib/pnl/parser.ts` + taxonomy `lib/pnl/taxonomy.ts` (single source of label→canonical
  mapping; also seeded to DB via `scripts/pnl-seed-taxonomy.ts`). Fingerprint sheet discovery,
  dynamic scenario/week column detection, unmapped queue (no silent drops), UTC serial dates.
- Ingest `lib/pnl/ingest.ts` + `/api/pnl/ingest` (n8n bearer `PNL_UPLOAD_TOKEN`, same feed-upload
  pattern) + CLI `scripts/pnl-ingest.ts`. Idempotent by sha256 file hash; soft-supersedes revisions.
- Overview view `/pnl` (Finance nav section, `page_key: 'pnl'`) + `/api/pnl/overview`.
- 8 detail views built (`/pnl/{costs,variance,weekly,volumes,carrier,labour,exceptions,data-quality}`),
  all reading a shared `/api/pnl/detail` + `/api/pnl/data-quality`, with pure aggregation helpers in
  `lib/pnl/derive.ts` and shared UI primitives in `components/pnl/ui.tsx`.

- Anomaly flagging (built 28 Jul): `pnl_anomaly_flags` table + `/pnl/flags` review queue +
  `/api/pnl/flags`. Deterministic checks at ingest in `lib/pnl/anomalies.ts` (reconciliation,
  total/pool vs-flex + MoM, carrier cost-per-parcel jump, CPU/CPO band, new unmapped/exceptional).
  Optional Anthropic judge `lib/pnl/anomalyJudge.ts` (claude-sonnet-4-6, forced-tool JSON,
  advisory only, fails closed). Wired into `ingest.ts`; Overview banner + Flags tab surface them.
  Shared `lib/pnl/load.ts` (loadDetail) used by detail route + engine.

**Known open items:**
- **Anthropic account is OUT OF CREDITS** (400 "credit balance too low") — the AI judge is
  code-complete but returns null until topped up. Then it produces the plain-English "does this
  look off / is it just a partial month" assessment on the Flags view.
- July2026 workbook is a PARTIAL month (only weeks 27-28 actualised) — flags correctly fire big
  MoM drops; a partial-month detector would reduce that noise (not yet built).
- Codex review (28 Jul) flagged real hardening TODOs: keep-first dedupe is fragile (classify the
  Current/Prior sub-table explicitly), validation still thin, exceptional costs can be missing from
  derived pool totals while headline includes them, ingest not atomic, `/api/pnl/*` not server-gated
  by `pnl` page_key (only `/pnl` page is), no RLS on pnl_* tables, no parser golden tests.

- Exceptional-cost recovery ledger (built 28 Jul): `pnl_exceptional_cases` table + `/pnl/recovery`
  view + `/api/pnl/recovery`. `lib/pnl/exceptionalCases.ts` seeds a case per material exceptional
  line at ingest, preserving human workflow fields; default responsibility/recoverability from the
  workbook commentary; recurring detection. Inline-editable ledger (responsibility, recoverable,
  status, credit expected/received, owner, notes). June seeded 7 cases, July 5 (all recurring).

- Reporting-period toggle (built 28 Jul): shared `PeriodSelector` in the P&L header (This month /
  pick a month / Year-to-date / All). `usePnlDetail` reads a `PnlPeriodProvider` context so the 7
  breakdown views + Overview all respect it. `lib/pnl/load.ts loadRange()` aggregates months
  metric-aware (sum costs/volumes, stock=last, drop ratios → recompute per-unit). `/api/pnl/detail`
  `?range=ytd|all`, `/api/pnl/periods`. Selector hidden on Recovery/Flags/Data-Quality.

**5-stage model status (28 Jul):** July revision `7ca3470d` ingested (supersedes prior July;
weeks to 07-20 now actualised, 07-27 not). Codex-reviewed + hardened: po_lines double-count fixed
(dedupe latest snapshot), empty-week gate (skips <£1k weeks like 07-27), zero-driver→unallocated,
variance sign = actual−modelled, carrier fee from run snapshot, GXO filter, full DDL in the patch
file. Wk27 reconciles (fulfilment exact; residual = carrier modelling variance). Deferred items CLEARED (28 Jul): full carrier coverage (RM rate-card + Amazon/FedEx/UPS by
weight-in-bucket via pnl_sku_carrier_bucket — variance shrank, Wk27 £12.2k→£8.6k), per-SKU
Real-cost/Variance editable column (PATCH /api/pnl/sku), dynamic empty-week gate (max £1k / 20%×
median prior 8wks), computeStageOps() extracted + lib/pnl/stageAllocate.test.ts (4 invariant tests
pass). Remaining nice-to-haves: Amazon/FedEx true rate cards (none provided — using their £ by
weight), historical inventory snapshots (CBM proxy), outbound cohort by shipment date.
GIT LESSON: `git commit` commits ALL staged files — a prior commit swept in the user's staged WIP
(supplier-conformance). Always `git reset -q` then add only intended files and verify
`git diff --cached --name-only` before committing.

**Model refinements (28 Jul):** (1) Sample bundles SP-MIXED & SP-LMNTWCB excluded from carrier
(table `pnl_alloc_sku_overrides.exclude_carrier`; carrier SQL fns drop them from order-lines so
their carrier redistributes to paying SKUs) — outbound/storage/inbound/returns still apply.
(2) POSM = 74 sqm carved out of storage (sqm_storage 1251→1177, new sqm_posm=74) as a SEPARATE
excluded line (~£415/wk), NOT on sellable SKUs. (3) `packaging_box_share` lever (default 1.0) —
only the box fraction of Packaging → outbound, rest (pick slips/bubble/dunnage) excluded.
**AWAITING FROM USER: the shipping-box £ or % for packaging** (to set packaging_box_share).
POSM SKU list available via `posm_stock` (~20 SKUs) if POSM ever needs SKU-level allocation.

**Downloads note:** only June2026 + July2026 P&L files exist (each with a `(1)` re-download that has
a DIFFERENT hash = a revision — untested against the supersede logic). July2026 is a partial month
(weeks 27-28 only actualised).

- SKU cost-allocation engine (built 28 Jul): `lib/pnl/allocate.ts` + SQL driver funcs
  (`pnl_sku_activity_drivers`, `pnl_sku_carrier_weight`) + read funcs (`pnl_sku_costs`,
  `pnl_sku_pool_totals`). Line-level allocation (share=driver÷Σdriver): direct labour→lines,
  overheads→orders, other split by line (packaging→orders, property/security/dep/MHE→inventory),
  carrier→chargeable weight, exceptional→UNALLOCATED (recovery ledger owns), mgmt fee→fee-eligible
  subtotal (reconciles). Drivers from shopify_orders/item_dims/wms_stock/po_lines/returns/
  fulfillments. Views `/pnl/sku` + `/pnl/allocation-audit`; POST `/api/pnl/allocate` (session or
  PNL_UPLOAD_TOKEN); CLI `scripts/pnl-allocate.ts`. June+July reconcile exactly (June £938,447 →
  £885,878 alloc + £52,569 unalloc=exceptional; 9,124 SKUs). Carrier is now allocated by
  weight WITHIN each carrier bucket (true buckets, not flat weight-share). GXO `tracking_company`
  code map (from user): 40000005=RM T48(SDD), 40000006=RM T24(NDD), 40000014=RM T24+signed →
  royal_mail; 80002002=Amazon STD, 80002003=Amazon EXP → amazon; 90005000=FedEx Domestic,
  90005003=FedEx Intl → fedex. June buckets: RM 99,433kg dominant, FedEx 4,491, Amazon 365, UPS 0,
  ~6% other (DPD/DHL). Inventory uses latest wms snapshot (not retained historically).
- Carrier rate card (built 28 Jul): `pnl_carrier_rates` table + `pnl_sku_carrier_modelled()`. RM
  is now RATE-MODELLED (parcels × service rate, scaled to the RM £ line) — more accurate than
  weight since RM charges per parcel. RM rates: Tracked 48 (SDD) £2.23, Tracked 24 (NDD) £3.11,
  +8% fuel +£0.60 signature. Amazon/FedEx stay weight-within-bucket. Rates live in the Carrier
  sheet of the workbook (not ingested) + editable in pnl_carrier_rates. UPS rate card (UPS Carrier
  Rates sheet) is by weight/zone, NDA'd, not ingested.
- SKU drill-down: `/api/pnl/sku-detail` + click-through drawer on /pnl/sku (pool breakdown per SKU).
- Codex UI verdict (28 Jul, credits restored): use **Recharts** + 6 shared chart wrappers; standard
  KPI-card contract; variance semantics (Actual−Benchmark, F/A labels, blue=Budget/violet=Flex/
  amber=Forecast, green=favourable/red=adverse, stable pool palette); sticky toolbar (period+
  benchmark+measure, drop "All"); restructure nav into Performance/Cost Analysis/Cost Drivers/
  Controls; merge Flags+Exceptions+Recovery into an "Issues" workspace; per-view viz (Overview
  ranked bars+diverging variance+trend line; Variance waterfall; Weekly stacked columns; SKU + Carrier
  scatter of cost/unit vs volume). Priority: shared visual system → rebuild Overview → toolbar/variance
  → waterfall → 3 operational scatters. FOUNDATION BUILT (28 Jul): Recharts + components/pnl/charts.tsx
  (TrendChart/RankedBarChart/VarianceChart/Sparkline); ui.tsx colour-blind-safe POOL_COLOUR (no
  green/red identity), costVariance()+VarianceBadge, KpiCard; Overview rebuilt on it (benchmark
  toggle, KPI sparklines, ranked pool bars, diverging variance, trend line, status strip). UI pass done
  (28 Jul): all six chart primitives built (Trend/RankedBar/Variance/Sparkline + Waterfall/Stacked/
  Scatter); Variance uses the benchmark→actual waterfall; SKU has a £/unit-vs-volume cost-to-serve
  scatter; Weekly uses StackedBarChart; Labour/Carrier bright colours swept to the muted palette.
  STILL TODO (optional): standardise a shared toolbar (period+benchmark+measure persisted in URL),
  merge Flags+Exceptions+Recovery into one "Issues" workspace, Carrier volume-vs-cost-per-parcel scatter.

**Still to build (later phases):** n8n auto-upload flow (POST /api/pnl/ingest, bearer `PNL_UPLOAD_TOKEN`);
remaining Codex actionable ideas — weekly Actual-vs-Flex control tower, carrier price/mix/leakage
pack, GXO contract scorecard; plus the hardening TODOs (API gating/RLS, atomic ingest, parser tests).

**CPO/CPU gotcha (fixed 28 Jul):** `cpo_excl_exceptional` has NO monthly fact (only a per-WEEK
line in the costs sheet), so monthlyByLine summed 5 weekly per-order ratios → £28.10 (≈5×£5.6).
Ratios must never be summed. Overview now COMPUTES both: cost_excl_exc = Total Costs line − Σ|exc
lines|; CPO = ÷orders (£5.30 Jun), CPU = ÷units (£1.84 Jun). NOTE: the sheet's "CPU Out only"
£5.30 is actually cost-per-ORDER (=our Cost/order), not per unit. Headline total now uses the
authoritative `total_costs` line, not the weekly pool-sum.

**Gotchas:** carrier has separate `carrier_estimate` vs `carrier_cash` accounting bases; mgmt fee
is 8% (verify exact eligible base); exceptional costs excluded from normalised CPU/CPO; the summary
repeats exceptional lines in a Current/Prior/Difference sub-table and the costs sheet has a trailing
undated month-total block — parser keeps first occurrence and warns.

**Week ownership ≠ calendar month (9 Oct 2026):** a monthly workbook owns weeks by
`reporting_month`, not by week_start's month — Sept file carries w/c 08-24 + 08-31, Oct file carries
w/c 09-28. The upload's `?month=` used to allocate only week_start-in-month, so boundary weeks were
never allocated (08-31, 09-28 sat missing from pnl_sku_costs + order feed for weeks). Fixed: month
resolution = calendar ∪ reporting_month, paged reads, post-upload heal, and a daily cron
`/api/cron/pnl-allocation-gaps` (06:40 UTC, `lib/pnl/allocationGaps.ts`) that heals + Slack-alerts any
closed week with ≥90%-of-median ACT lines and no success run (or one older than the active revision).
