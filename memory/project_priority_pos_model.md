---
name: project-priority-pos-model
description: "What the Priority POs page's numbers mean and the modelling decisions Yasin made on 21 Oct 2026 (stalled split at 60d, rank by sales at risk)"
metadata:
  node_type: memory
  type: project
  originSessionId: 10ca08f7-3e2b-4f6a-b1d6-9c623c252216
  modified: 2026-10-21T12:26:09.966Z
---

`/priority-pos` is meant to be the single answer to "which inbound PO do we chase first". Decisions Yasin made on 21 Oct 2026 after a calculation audit:

- **Stalled split at 60 days late.** POs more than 60 days past their arrival date go in a separate collapsed "Stalled" section, never the main ranking — the action there is supplier escalation, not booking a slot. 60 matches `inbound_forecast_v2(p_dead_days => 60)`, so the two surfaces agree on when a PO is dead. POs with *no* date stay live (absence of a date isn't evidence of death). Before the split, 35 of 100 rows were stalled and held 42% of attributed revenue; there are ≥100 stalled POs in total.
- **Default sort is sales at risk, highest first.** ETA is one click away.

Number semantics to preserve:
- **"Sales at risk" is a £/day rate**, not a recoverable amount — it is `last_14_avg_sales` (14-day average daily sales) summed over out-of-stock variants. Always label it `/day`.
- **The per-PO column double-counts by design** and sums to roughly 2–4× the headline: a SKU on several open POs contributes its full rate to each, because booking any one unblocks it. Compare rows, never total them. The page says this under the table.
- **The headline is parity-matched to ThoughtSpot (±~3%) over the whole base set**, so it deliberately includes deliberately-sold-out lines. Don't "fix" it by filtering them out — label them instead (`is_oos_row` on `lost_revenue_snapshot` is the cron's own OOS predicate; rows failing it are 'Sold out', ~14% of the headline).

**Floor-raised POs are excluded** (22 Oct 2026). Child POs `PO-xxxxx-C-n` (split off a parent at goods-in; parents declare them in `raw->childPurchaseOrderIds`) and holding POs `PO-H-xxxxx` (all vendor "GXO Extra Units UK") describe what was found on the floor, not a supplier commitment, so they are not chaseable inbound. `PO-xxxxx-B-n` is left in — only 3 exist and no parent declares them. Shapes in `healfops_pos`: ~9.6k `PO-#`, 2.3k `-C-`, 214 `PO-H-`, 138 `AA-#` (Active Ants/EU, legitimate), 8 `EU-#`.

**Carrier tracking** lives in `healfops_pos.raw` as `carrier`, `trackingNo`, `carrierStatus`, `carrierEstimatedDeliveryDate` — pull with a narrow PostgREST JSON select (`carrier:raw->>carrier`), and cast the result `as unknown as T` because JSON-path aliases defeat the inferred row type. Only ~1 PO in 7 has it. `carrierStatus` values seen: In Transit, CollectionScheduled, Delivered, On hold, Partially delivered. `trackingUrl()` in `lib/relabelling/inboundForecastV2.ts` builds the carrier link and is safe to import client-side (type-only imports).

**Arrival confidence** is a ladder of observed facts, not a score, so the badge can always name its reason: booked slot / carrier in transit / delivered → Likely; collection scheduled / tracking issued / vendor confirmed and not yet due → Possible; on hold, overdue, or past ETA with nothing → Unlikely.

**Day sheet link**: `/api/lost-revenue/skus` serves the current OOS SKU set (`is_oos_row` only, SKU keys upper-cased) and the inbound day sheet flags arriving POs carrying one with a LOST REV pill beside HIGH VALUE. Computed from each PO group's own `lines`, deliberately NOT in `aggregateForecast` — that is shared with /inbound-forecast and /report.

**Page is organised by arrival window** (22 Oct 2026, Yasin's call): grouped `now` (due yesterday→tomorrow, or carrier delivered/out-for-delivery) → `overdue` → `this_week` → `later` → `no_date`, sales at risk desc inside each. The 100-cap is taken on revenue BEFORE regrouping so no high-value PO is lost. Top of the list = what is on the floor or landing.

**Urgency band hides the figures from GXO.** CRITICAL ≥£500/day, HIGH ≥£250, MEDIUM ≥£100, else LOW — absolute, not percentiles, so a PO cannot change band because the rest of the list moved. Every £ on the page and in both CSV exports is gated behind `showMoney = me !== null && me.role !== 'gxo'`; `useUserRole()` returns null while loading and on failure, so it defaults to hiding.

**Carrier evidence must be aged.** Reuse `inbound_forecast_v2`'s rule: a moving status (In Transit / Out for delivery / Partially delivered) is live for 14 days, a pending one (CollectionScheduled / On hold / Delivery hold) for 28, from `raw->>carrierStatusSince`. Check bad news (holds) before good news, and treat a booked slot missed by more than 3 days as a missed slot, not a promise.

**Floor-raised POs must stay in the has-inbound test.** Filtering them out of the PO lookup entirely pushed 7 SKUs into "no incoming PO" — a reorder signal for stock already coming. Drop them from the ranking, `also_on_pos` and vendor-declined instead; a SKU whose only PO is floor-raised then correctly appears in no actionable section.

Still unmodelled (known, accepted for now): no weighting by `ordered_qty` vs rate of sale, partial confirmations treated as full, and no ETA proximity weighting — a PO landing Friday scores the same as one landing in eight weeks.

Related: [[project-inbound-portal]], [[project-relabelling-inbound-forecast]], [[ref-postgrest-not-in-drops-nulls]]
