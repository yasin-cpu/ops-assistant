---
name: project-fefo-replen-worklist
description: "Stock → FEFO \"Replen worklist\" tab — forward-looking list of batches GXO must replen from; counts copack/floor locations the exception detector ignores"
metadata:
  node_type: memory
  type: project
  originSessionId: 6c81a0fd-9cc3-4a33-b8b5-50133c3582ee
  modified: 2026-11-11T15:45:01.136Z
---

Stock → FEFO gained a third tab, **Replen worklist** (`/stock/fefo?view=worklist`, built 11 Nov 2026). It is the forward-looking half of FEFO: today's GXO stock file, every batch sitting off the pick face that is shorter-dated than everything in its SKU's face, with location + quantity, shortest shelf life first. CSV export (`/api/stock/replen-worklist?format=csv`) is the artefact that goes to GXO. Reads Snowflake live (~7–10s), not the nightly `fefo_refresh` pack.

**Why:** the "Potential FEFO exceptions" view is backward-looking evidence of a breach; it names stock that is still ageing and gives nobody an instruction. Separately, the exception detector counts only `BA**` (non-BAZ) as replenishable — deliberately, so the accusation survives GXO pushback — which makes Good Stock in copack / floor / IC / R locations structurally invisible. Nothing ever pushed it forward and it quietly expired.

**How to apply:** the worklist counts `BA**` bulk *plus* COPACK/CO2BAY, FLOOR/INBFLO, `R`, `IC INV*`. Excluded as not genuinely replenishable, with units reported rather than dropped: `BAZ*`, `PAOSAMPLE*`, RESEARCH, DOOR*, DR*, REP, S, BAYAD*. Yasin's call (11 Nov 2026): **the exception detector was deliberately NOT widened** — the 62.69% breach rate already quoted at GXO must not move. Keep the `pick`/`bulk` regexes in `lib/stock/replenWorklist.ts` identical to `lib/gxo/stockSnapshots.ts`. See [[project-fefo-snapshot-proof]], [[project-expiry-writeoffs-fefo]], [[ref-copack-location-split]].

**Fourth tab, "Latest breaches"** (`/stock/fefo?view=latest`, built 11 Nov 2026): the alert half. Reads the nightly `fefo_refresh` pack (`fefo_replen_exceptions`) at EVENT grain, newest stock file first — which replens took a longer-dated batch into the face, what sat replenishable instead, and whether that stock is now inside 90 days of expiry. Red is reserved for that write-off risk; volume alone never colours it. A count + dot sit on the tab from `?days=1&summary=1` (~200ms). API `/api/stock/fefo-breaches`.

**Daily Slack digest** (`/api/cron/fefo-breach-digest`, weekdays 08:00 UK via the 07:45+08:45 UTC pair gated on London hour 8): posts the previous file's breaches. Off until `FEFO_DIGEST_ENABLED=1` is set in Vercel — until then the route returns the message it would have sent. `FEFO_DIGEST_WEBHOOK_URL` gives it its own room, `FEFO_DIGEST_SLACK_MENTION` changes who is tagged. `fefo_runs` is NOT in the cron watchdog register (it has no success-timestamp column), so the digest's own staleness line is the only guard against a dead refresh reading as a clean night.

**Priority rule (Yasin, 11 Nov 2026) — urgency is the passed-over batch's own shelf life, NEVER the size of the gap.** RE-LY-MANG gave away 1,450 days but both batches run past 2030, so both sell through and it belongs at the bottom; a pallet with 52 days left belongs at the top whatever its gap. Bands off days-to-expiry: write-off risk <90, urgent <180, watch <365, low ≥365. The GXO export is one row per BATCH (not per breach — a stranded batch is passed over afresh each day, and repeats are a column), ordered band → soonest to die → most units, with already-moved batches below ones still in bulk.

**`a_location` is NOT a replen source.** `fefo_replen_exceptions.a_location` is one `any_location` across ALL of a batch's stock, so for a batch in both bulk and a face it prints the PICK FACE — reading as "replen a primary location from a primary location", which GXO cannot do (Yasin, 11 Nov 2026). 119 of 1,213 rows in a 7-day window. These are NOT false breaches: all of them have `a_bulk_available > 0`. Always derive a `source_location` by re-checking the location family and falling back to "in bulk, N bays"; exact bays + quantities only ever come from the Replen worklist export.

**Money shown = at-risk only** (Yasin, 11 Nov 2026): short-dated (<90d) stock STILL in bulk, not everything walked past. The week reads £14,904, not £733,933 — valuing stock with years of shelf life as "at risk" loses the argument instantly.

**Trap:** units passed over must be capped per `(sku, batch)` in EVERY rollup, not just per event — a stranded batch is passed over afresh each time anything newer goes past it, so summing across days counts stock that exists once. 7-day window: 97,146 units / £1.45m before capping, 51,435 / £738k after.
