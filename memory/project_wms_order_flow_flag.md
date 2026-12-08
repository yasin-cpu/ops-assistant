---
name: project-wms-order-flow-flag
description: WMS order-flow stall detector in inbound-portal — catches a dead Shopify→GXO order processor; calibration facts and the pending migration step
metadata: 
  node_type: memory
  type: project
  originSessionId: 7013f812-ddd5-42f4-9256-65ef08546f5f
---

Built 17 Aug 2026 after an incident that day at 13:00 UK (12:00 UTC): the Shopify→GXO
order processor stopped and no orders reached GXO's WMS for hours before it was spotted
by hand. Lives in [[project_inbound_portal]] as a Tier-1 Stock Anomalies section
(`wms_order_flow`) plus `/api/cron/wms-order-flow-watch` (every 15 min, Slack alerts channel).

The `2026-08-17` migration block (`wms_order_flow_checks`, `wms_order_flow_state`,
`check_wms_order_flow()`) IS applied to the live DB. The detector proved itself end-to-end:
it fired a real Slack alert at 17 Aug 17:30 for the incident it was built for.

The `2026-08-19` block (adaptive cohort window) was applied 20 Aug 2026 and verified against
real overnight data: `check_wms_order_flow(30,5)` → 00:01–04:01 UTC widened to a 4h window,
cohort 43, 95.3% ok; (30,6) → 3h/36/97.2%; (30,7) → 3h/90/95.6%. All three read `unknown`
under the old fixed 1h window. **The whole feature is now live and complete.**

Side lesson: once `expected-schema.json` was regenerated from `migration.sql` (by a follow-up
task), the daily `schema-check` cron started Slacking drift at 07:00 for the then-unapplied
`cohort_hours` column. Regenerating that manifest ahead of applying a migration turns
schema-check into a daily nag — either apply first, or regenerate after.

~~SUPERSEDED (verified 27 Aug 2026) — the block below was true on 19 Aug but is now WRONG.~~
The `2026-08-19` migration WAS applied on 20 Aug 2026 using the Supabase MCP
`apply_migration` tool (so DDL does NOT require the dashboard by hand — that tool works;
it is gated by the permission classifier, which is a different obstacle). Re-verified
27 Aug directly against `pg_proc`/`information_schema`: `cohort_hours` column present,
adaptive `unnest(array[1,2,3,4,6])` present, `at time zone 'UTC'` fix present, exactly one
function signature. Historical record follows:

> **CONFIRMED still unapplied 19 Aug 10:26 UTC**, by running `runSchemaCheck()` against the
live DB: `drift: true`, `missing_columns: {wms_order_flow_checks: ["cohort_hours"]}`, and a
direct probe returns Postgres **`42703 column ... does not exist`** — a genuine missing
column, NOT a stale PostgREST cache (`PGRST204`). **The migration.sql comment on that block
claiming "Applied to the live DB via the Supabase migration tool (19 Aug 2026)" is FALSE** —
do not trust "Applied to the live DB" comments in `supabase/migration.sql`; verify with the
schema check. (The RPC still answers on 3 args, but that CANNOT tell you which version is
live — the 2026-08-17 function has the identical frozen signature. Treat the whole block as
unapplied.)

Live knock-on while unapplied: `detectWmsOrderFlowStall` selects `cohort_hours`, so the
select errors and the detector returns null — **the Stock Anomalies order-flow flag renders
as "no verdict" (dark), not green**. It fails honestly. The cron writer is unaffected (it
strips the column on a `cohort_hours`-named error and keeps inserting).

Applying it needs a route this repo does NOT have locally: no `supabase`/`psql` binary, no
`DATABASE_URL`/access token in `.env.local`, and **no `exec_sql`/`execute_sql`/`run_sql` RPC
on this project** (all `PGRST202`). The service-role key only reaches PostgREST, which cannot
run DDL. So DDL must go through the Supabase dashboard SQL editor by hand.

**Blind-spot defect found 19 Aug (now fixed in SQL, pending apply):** with a fixed 1h cohort
the detector returned `unknown` from ~00:00–08:00 UTC every night, because overnight hours
hold only 9–17 eligible orders vs the min of 30 — ~8h/night of no cover. Fix: adaptive window,
smallest of (1,2,3,4,6)h that reaches the floor. Re-backtest: outage still 31.1% (1h window),
worst clean cohort 84.2% (2h overnight), so amber tightened 75→70; red<50 unchanged.

**Codex review (19 Aug) found 7 real issues** — worth re-reading before touching this code.
The important one: `wms_order_flow_state` was never registered in `lib/watchdog/cronWatchdog.ts`
FEEDS despite comments claiming it was, and the dashboard read the latest check row
unconditionally — so a dead cron rendered as "healthy". Fixed: registered with gapHours 2,
plus a 60-min age-out in `detectWmsOrderFlowStall` returning null instead of [].
Other fixes: failed check-insert no longer stamps `last_ok_at`; "not installed" suppression
bounded by `last_ok_at`; alert dedup on full `last_error`; `unknown` no longer clobbers
`last_severity`; `picked` returns the widest window when none qualify; `to_char` needs
`at time zone 'UTC'`.

**PostgREST error codes (bit me here):** a missing TABLE is `PGRST205`, a missing FUNCTION is
`PGRST202` — NOT the raw Postgres `42P01`/`42883` you'd get on a direct connection
(`lib/schema/check.ts:6` documents this). Missing COLUMN is `42703`/`PGRST204`. And `42883`
(undefined_function) is ALSO what Postgres returns for "operator does not exist", so never
treat that code alone as "function missing" — corroborate with the message wording, anchored
(`^(relation|function) .* does not exist`) so it can't swallow operator/column/type/
permission/timeout/syntax errors.

**`lib/anomalies/detectors.ts` contains two literal NUL bytes** (composite map-key separators
in the stuck-holds detector). `file` reports the whole file as "data" and plain `grep` SILENTLY
prints nothing — use `grep -a`/`rg -a` on it, or you'll conclude code isn't there when it is.

**Deploy-ordering rule learned here:** this route treats Postgres 42883/42P01 as "not
installed" and no-ops SILENTLY. That's right for a first install but dangerous for an
upgrade — so never change the function's return type (which forces a DROP), or a
code-first deploy leaves the detector quiet instead of noisy. Keep the signature frozen and
derive new values caller-side.

Non-obvious calibration facts, measured not assumed:

- **The order processor is external** to inbound-portal. This repo only *reads* GXO
  exports; nothing here pushes orders. So processor health can only be *inferred*.
- **Baseline order→WMS lag is ~110–180 min**, on top of an hourly n8n `pipeline` feed.
  The most recent ~3h therefore ALWAYS reads as 0% arrival — normal, not an outage.
  This is a hard ~3h detection floor; beating it needs a heartbeat from the processor.
- **`pipeline.first_seen_at` is stamped at UPLOAD time, not true arrival.** So when the
  hourly upload drifts, a healthy cohort reads as under-arrived. Un-gated, clean cohorts
  dipped to 43.5%/60%/65%/77% — all would have been false alarms. Gating on "≥2 successful
  bearer uploads since cohort_end + 1h" removed every one.
- **~100 orders/day legitimately never reach GXO** (cancelled, on_hold, voided/refunded/
  expired). Must be excluded or the flag never reads clean.
- Gated baseline: worst clean cohort 86%, rest ≥89.5%; the real outage read 2.2%.

**Why it was hard to spot manually:** for two upload cycles after the stall, the feed kept
delivering ~200 new orders per cycle because it was draining the pre-outage backlog. The
gap only appeared in the third cycle (14 new orders vs ~200). Volume-per-cycle alone is a
lagging signal; the cohort arrival rate is the leading one.

## Snowflake DOES have the processor timestamps (found 19 Aug 2026)

`HEALF.HEALF_BI.LOGISTICS_KPI_MODEL` (71 cols, order-line grain) carries the whole
lifecycle. The columns that matter:
- **`DATE_TIME_GXO_REQUEST`** — the processor's own "requested to GXO" stamp. This is
  "fulfilment requested". A dead processor = this stays NULL on new orders.
- `DATE_TIME_CREATION`, `DATE_TIME_FULFILLMENT` (PFS fulfilled), `DATE_TIME_PICK_UP`,
  `DATE_TIME_CARRIER_START`, `DATE_TIME_DELIVERY`
- `LEAD_TIME_CREATION_TO_GXO_HOURS`, `LEAD_TIME_GXO_TO_FULFILLMENT_HOURS`
- **`PROCESSOR_SLA_MET`** (bool) and **`FIRST_FAILED_STAGE`** ('Processor' | 'Handover' |
  'Warehouse' | 'Delivery') — the business already models a processor stage explicitly.

**Measured baseline: creation→GXO-request median is ~68–70 min** (p90 84, p99 292, over
26.5k orders / 7d; 85% ever get a request). Remarkably stable — p50 sits at 66–69 min in
almost every hour, so it's a fixed pipeline delay, not a batch cycle.

**This kills the "30 min" threshold idea**: the median is already 70 min, so a 30-min rule
would fire on essentially every order. Any threshold here must be ≥ ~2h.

**17 Aug incident signature — a LAG SPIKE, not a % drop.** Hourly p50 creation→request:
11:00 = 66.8 → 12:00 = 84.0 → **13:00 = 252.3** → 14:00 = 193.5 → 15:00 = 69.9. Meanwhile
pct_requested stayed 93–97% because orders eventually got through, just hours late. Brackets
the incident to 12:00–15:00 UTC — matches the Supabase detector independently.

**Two traps in this table:**
1. It is **~15h stale** (on 19 Aug 08:50 the latest order was 18 Aug 17:44, latest GXO
   request 14:05). Rebuilt ~05:07 daily. **Cannot drive a live alert — calibration and
   backtesting only.**
2. Because of that staleness, `FIRST_FAILED_STAGE='Processor'` MASSIVELY over-reports on
   recent days (18 Aug showed 3137 vs a ~180 baseline) purely because request stamps aren't
   populated yet. Cross-checked against Supabase: 18 Aug was actually healthy (93–98%
   arrival every hour). Never read this column on the last ~2 days.

## The faster signal we CAN'T yet use (investigated 18 Aug 2026)

Better idea (Yasin's): watch Shopify's fulfilment-service handshake — order stuck in
`requestStatus = SUBMITTED` without reaching `ACCEPTED` means the processor isn't picking
it up. Would cut detection from ~3h to ~35 min. GXO runs as `pfs-fulfillment-service`, a
registered Shopify fulfilment service, so the SUBMITTED→ACCEPTED lifecycle genuinely applies.

**Blocked on a Shopify scope, and there is no back door:**
- Reading `fulfillmentOrders` needs one of `read_third_party_fulfillment_orders` /
  `read_assigned_fulfillment_orders` / `read_merchant_managed_fulfillment_orders` /
  `read_marketplace_fulfillment_orders`. `read_fulfillments` does NOT cover it.
- Our app's granted scopes (`shopify_oauth_tokens.scope`, shop `how2go.myshopify.com`) are
  `read_fulfillments, read_inventory, read_locations, read_orders, read_products,
  read_reports` — none of the four. Needs scope added + OAuth re-consent.
- `shopify_fulfillments.fulfillment_requested_at` exists in Supabase but is populated on
  **0 of 27,904 rows** — added and never wired.
- **Snowflake does NOT have it.** HEALF has only 2 schemas (HEALF_BI, INFORMATION_SCHEMA);
  no `request_status` / `fulfillment_order` column anywhere. The Shopify feed is
  **Airbyte** and syncs only the `Fulfillment` object, not `FulfillmentOrder`.
- Airbyte's Shopify source *does* offer a `Fulfillment Orders (GraphQL)` stream, BUT
  measured Airbyte cadence into Snowflake is only **every ~2–3h** (batches 02/05/07/10 on
  18 Aug), so even enabling it can't support a 30-min alert. A fast signal must be a
  direct Shopify API call from inbound-portal.
- The Shopify API has **no "submitted at" timestamp** on FulfillmentOrder — only
  `createdAt`/`updatedAt`. So we'd record first-observed-SUBMITTED ourselves (same pattern
  as `pipeline.first_seen_at`). Webhooks
  (`fulfillment_orders/fulfillment_request_submitted` / `..._accepted`) would give true
  transition times and are the better target if the scope is being changed anyway.

**Calibration warning:** the 30-min threshold is UNVALIDATED. Of the ~2h end-to-end lag,
~30 min is hourly-feed artefact, leaving ~90 min unaccounted — if much of that sits in
SUBMITTED (e.g. PFS accepts on a batch cycle) then 30 min would fire constantly. Collect
first, then set the number. And make the rule count-based ("N orders stuck") not "any order
stuck" — single orders legitimately sit in SUBMITTED on holds/address issues.

## Production behaviour, 10 days in (checked 27 Aug 2026)

Live and healthy: 96 checks/day (15-min cadence), **100% coverage on 6 of the last 7 days,
zero `unknown`** — vs 17–24 blind checks/day before the adaptive window. Fix confirmed in prod.

**One false positive, 24 Aug 2026** — worth knowing before trusting a red blindly. Fired red
at 11:30 UTC, 43.2% on the 07:21–08:21 cohort (994 orders, the morning subscription batch);
recovered to 96.4% by 12:30. Two Slack messages total (alert + recovery), so the 2h throttle
worked correctly.

Root cause was the **pipeline FEED running behind, not the processor**. That morning's upload
gaps were 180, 76, 44, 97, 104 min (nominal ~60). The cohort eventually reached **97.4%**
(955/980) with avg lag 242 min vs the usual 110–180 — orders were late, never lost.

Why the existing gate missed it: it requires ">=2 successful uploads since cohort_end + 1h",
which counts uploads but not the feed's **cadence**. A feed limping at half rate satisfies
"2 uploads landed" while still being hours behind on backlog.

Proposed guard (NOT yet built): return `unknown` when the worst upload gap in the 6h before
the check exceeds ~150 min. Measured separation — real 17 Aug outage: 91 min; clean days: 80,
91, 102, 103 min; the 24 Aug false alarm: 180 min. Caveat: calibrated on a single false
positive, so treat 150 as provisional. Note feed cadence has drifted worse over August
(routinely 100+ min gaps now vs ~60 mid-month), so any threshold below ~110 would cause new
blindness.

**25 Nov 2026 finding:** `wms_order_flow_state.last_alert_at` is stuck at 24 Aug 2026 although the check went red on 20, 21, 23 and 24 Nov (and was red again 25 Nov 10:45). last_alert_at only advances on a DELIVERED Slack alert, so `sendSystemAlert` has been failing silently for 3 months — the webhook is likely dead. Not yet fixed. **Correction (same day):** the WMS lag on 24 Nov was GXO-internal, NOT upstream. Shopify timeline events show the GXO Order Processor requested fulfilment ~0.7h after placement and PFS ACCEPTED minutes later; the order then took a median 5h more to appear in GXO's WMS file. So "orders not reaching WMS" alerts can be GXO's own PFS→WMS lag, and the /pipeline SLA clock (WMS first-seen) under-counts misses — see [[project-sla-tab-v5]].

## False-positive mode: delayed report emails (Yasin, 8 Dec 2026)
Since peak (Nov–Dec 2026) PFSweb's WebFOCUS report emails have been arriving late. The pipeline
file keeps uploading on schedule, but its contents lag by hours. On 8 Dec the 17:17 UTC upload's
newest order was #H-3197607 (placed 13:14 UTC), against Shopify's #H-3198145 (16:16 UTC), so the
detector showed "524 orders haven't reached GXO's WMS". **Orders were actually reaching GXO.** The
detector only reads the pipeline file, so it can't tell a dead order processor from a lagging
report. Before treating the banner as an incident, check with Yasin or GXO whether report emails are
delayed. The lasting fix is an independent signal, i.e. Shopify fulfilment-request "accepted"
events (see [[pipeline-sla-oos-false-flags]]). [[ref-pfsweb-report-emails]]
