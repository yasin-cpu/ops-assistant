---
name: project-gxo-mispick-weekly
description: Monday GXO mispick email + rebuilt VoC GXO Weekly tab — fault classifier, swap-finder, calibration figures, and the dead Snowflake Gorgias feed blocking it
metadata:
  type: project
---

**Monday 08:00 GXO mispick email** (built 21 Oct 2026, commits 2b94c23 → 5d73303, on main). Goal: GXO see only errors genuinely theirs, with the mechanism and a counterpart order where someone else holds the goods. Recipients = Yasin only for now; high-value threshold £100.

**BLOCKER, 21 Oct 2026 — the Gorgias feed is dead and nothing alerts.** `HEALF.HEALF_BI.FCT_GORGIAS__TICKETS` has `max(UPDATED_DATETIME) = 2026-10-12 10:44:51.992` — frozen 9 days, 640,918 rows. Both `complaints_sync_state.updated_cursor` and `gorgias_contacts_sync_state.cursor_updated_at` sit on that exact timestamp. The crons RUN and report SUCCESS (`last_error` null, `last_completed_at` set) with `last_run_tickets: 0` — a **vacuous success**, not a crash, so the existing watchdogs never fire. This is a BI-team pipeline problem, not a portal one; `shipment_lots` is healthy. Until it is fixed the weekly email reports ~0 every week. Worth a watchdog on cursor age, not just on run success.

**Pipeline** (`lib/complaints/gxoWeeklyReport.ts`): candidates → fault gate → investigation → stored report → email + tab, both rendered from the same stored object.
- **Candidates** come from `complaint_class in (missing, wrong_item, mispick)` + order number, NOT the old `isWarehouseAttributable` keyword regex over the agent's reason tag. That regex only admitted tags containing "mispick"/"gxo issue"/"wrong item", so a real mispick tagged plainly "missing" never reached GXO. Recall from the wide net, precision from reading the body.
- **Fault gate** `lib/gorgias/gxoFault.ts` (Codex-drafted, calibrated here). Three-way decision so an unreadable body neither convicts nor exonerates; fails closed.
- **Per-subtype acceptance floors are essential.** A single 0.90 bar returned **0 of 60** real complaints. Self-reported confidence differs by fault kind: `wrong_item_shipped` 0.78/0.92/0.95 (min/median/max, n=21), `missing_item` 0.72/**0.82**/0.88 (n=12, NEVER reaches 0.90), `foreign_client_stock` 0.91–0.92 (n=3), `partial_short_pick` 0.75 (n=1). Floors: missing/partial 0.80, wrong_item/extra 0.85, foreign 0.90. Re-gated: 24/60 reportable ≈ **15/week**.
- Classification runs **6 concurrent** (`mapLimit`). ~250 candidates/week × ~4s serial = 8–10 min against a 300s cron ceiling → would have timed out every week. Measured 70 in 50s.

**Mechanisms** (`lib/complaints/mispickInvestigation.ts`) — the bit GXO can act on: `duplicate_pick` · `pick_face_neighbour` · `parcel_swap` · `foreign_stock` · `short_pick` · `unknown`. Only `parcel_swap` has a second customer holding someone else's goods (and the one who got the dearer parcel rarely complains).
- **Container id is the swap signal**: 1:1 with an order, runs in pack sequence. Proven live — a £259 QuietOn 4 order (#H-2946253, container 47756193) matched #H-2946239 **11 containers away** carrying the amber multivitamin the customer photographed; a toddler-vitamin order matched its counterpart **1 container away**.
- **`pipeline.first_picked_at` is NOT a signal** — batch-stamped, 1,163 lines share one second. Don't reach for it again.
- **Location geometry**: `AAA99 99X9` parses 99.4% of 7,045 real cells (zone/aisle/bay/cell). P-zone = pick face, B-zone = bulk; prefer the pick face, that's where a wrong-cell grab happens. Staging names (COPACKMEZZ, CO2BAY…) parse to null rather than inventing adjacency.

**Three false-accusation traps found by running real weeks** (all fixed, all regression-tested):
1. `foreign_stock` fired on ANY unmatched description — reported "Thorne 15mg Zinc Bisglycinate" as another client's stock, though Thorne is a brand we stock heavily. Now needs `catalogueKnowsAnyWord === false` (shares no word with ANY product). "Westland Epsom Salts" clears that bar; verified no Epsom shipped from our catalogue that day.
2. Actions named a SKU that wasn't on the order (`IB-SK-15` on #H-2891755) — the complaint's attributed SKU is a guess made elsewhere. Now cross-checked against dispatch lines.
3. `matchCatalogueItem` refuses to guess: needs 60% token overlap AND a clear margin over the runner-up, so "kids multivitamin" returns null rather than picking one of a dozen.

**Pending**: apply `supabase/patches/2026-10-21a_gxo_weekly_reports.sql`; set `GXO_WEEKLY_MAILER_URL` / `GXO_WEEKLY_MAILER_TOKEN` (deploy `scripts/apps-script/inbound-forecast-mailer.gs` a second time with `RECIPIENTS = yasin@healf.com` — recipients live in script properties, never the payload). `components/complaints/GxoWeekly.tsx` + its route are now unreferenced, left for one cycle.

**Gorgias attachments are not in our data at all** — photo-only complaints ("please see the attached photos") can never be auto-placed. Related: [[ref-complaints-order-number-split]], [[project-complaint-dashboard]].

**GROUND TRUTH EXISTS — the GXO x Healf Log Sheet** (`1A62mfwLoWfVzanTuluZdtXDK2uf0hSx5muzhbELjgmY`, owner camille@healf.com). Read it with the gviz CSV export by tab gid, the same route `lib/relab/productsToSend.ts` uses: `https://docs.google.com/spreadsheets/d/<ID>/gviz/tq?tqx=out:csv&gid=<GID>` — do NOT pull it through the Drive connector, it is 2.7MB and the base64 will blow context.
- Tab **gid 184615989 "GXO Issue Claude"**: 1,590 rows, ALL `Status: Confirmed`, order dates 17 May 2025 → 17 Oct 2026. Columns include Root Cause (Suspected), **SKU of Incorrect Item Shipped**, **SKU of Correct Item**, Unit Cost, Product-Page Price, Fulfillment Cost, Total Loss, Gorgias Link, Flag Source, Notes ("VERIFIED — …"). **591 rows name BOTH the wrong SKU and the right one** = swap ground truth.
- Human root-cause taxonomy, which maps cleanly onto our mechanisms: Missing Item 986 → `short_pick` · Order mixed during pick/pack 315 → `parcel_swap` · Picker Error 261 → `pick_face_neighbour`/`duplicate_pick` · **Incorrect Item in Location 15** (wrong stock physically in the pigeonhole — WE HAVE NO EQUIVALENT) · Received only sample 13.
- **Their cost model, already agreed with GXO**: unit cost + product-page price + **£5.50 fulfilment = Total Loss**. Running total £108,653 on this tab (£124,051 on "GXO MISPICKS Nov onwards"). Our report measures "value of the affected order" instead — a DIFFERENT number from the one GXO has agreed to. Switch before anything goes out.

**VALIDATION RESULT (21 Oct 2026, 84 human-verified orders dated 20 Sep – 12 Oct):**
- Recall: we hold a complaint for only **47 (56%)** in `gorgias_complaints`, 50 (60%) in either source. **34 (40%) are invisible to us entirely.**
- **Why: `Flag Source` on 26 of those 34 is "Slack #customer-feedback".** The single largest source of missed GXO errors is a Slack channel we cannot read — Yasin's instinct to ask about it was right. Gorgias Net 2/3 accounts for the other 11.
- All 47 we DO hold fall inside our candidate `complaint_class` filter, so the class net loses nothing — the loss is upstream of it.
- Precision: 17 of our 64 confirmed for w/c 5 Oct appear in the human log (27%). CW logs selectively so absence is not disproof, but it is not confirmation either.
- Mechanism agreement where both have an opinion: **5 agree / 5 disagree**, and the disagreements are systematic: (a) we called `parcel_swap` twice on container gaps of 45 and 239 where the human said Picker Error — `SWAP_CONTAINER_WINDOW = 250` is far too loose; (b) three THRN Basic Nutrients 1/Day-vs-2/Day cases we called `duplicate_pick` are "Incorrect Item in Location" to the human — calling duplicate_pick off an AMBIGUOUS candidate set is unsafe, because "it is already on the order" is a coincidence of the variant family, not evidence. Our own repeat-hotspot panel already fingers that cell (PAJ20 01 C, 4×).

**LOSS MEASURE SETTLED (21 Oct 2026, commit d0d4893).** Yasin: the log sheet's `unit cost + product-page price + £5.50` is **NOT agreed with GXO** — Healf invented it. Do not treat the sheet's Total Loss as authoritative. It also double-counts (cost AND retail of the same unit).
- Use **`lib/mispicks/costModel.ts`** — it already existed, is "agreed with ops", and already backs the Mispick Cost tab. Its principle: *the customer already PAID for the correct item, so re-shipping it is not a loss, only the extra handling is; a returned item comes back to sellable stock so it costs handling, not COGS.* Rates F=£6 outbound, R=£3 inbound. A Snowflake `DAILY_KPIS` refund makes the figure `confirmed`; otherwise it returns a low–expected–worst RANGE. Quote the range, never the point.
- Same week, re-costed: **£5,965 (retail of affected orders) → £453 expected, range £231–£1,229.**
- COGS source is `dim_cost.single_cost` (same as the Mispick Cost tab). Coverage is perfect — 33/33 named SKUs priced.
- **The real gap is naming WHICH line went missing**: 24 of 64 rows never identify it, and they are multi-line orders where guessing would put a specific SKU and cost in front of GXO on no evidence. Those rows carry only the £6 handling fee, so the total reads LOW — the coverage count travels with the headline and it is labelled a floor. Single-line orders are unambiguous and are resolved (recovered 3 rows, incl. a £200 unit). **Next fix: have the classifier return which ordered line the customer says is missing — the body usually names it ("no Omega Oil") and it reads the body anyway.**
- High-value flag re-based on **worst-case loss ≥ £50** (was "order retail ≥ £100"). Median unit cost in a real week is £13 with a tail to £308, so this catches the tail. 3 rows vs 19 under the old measure — the old flag was finding large ORDERS, not large losses.

**RECOVERY EVIDENCE, not optimistic defaults (21 Oct 2026, commit 251a4c4).** Yasin: "if customer received the wrong item, where is the right item? maybe someone else received it and has not flagged it — this is potential loss." Correct, and `costModel.ts`'s DEFAULTS were assuming it away: `missing` → resend_only (unit stayed on the shelf), `wrong_item` → return_resend (wrong unit comes back to stock).
- **Measured: only 3 of 64 confirmed errors in a real week have a row in `returns`.** 95% of the time the customer keeps what arrived and we ship a replacement — two units out of the door, one paid for. Resolution is now per-incident: a recorded return → `return_resend`, otherwise → `keep_resend`.
- Same week: **£453 → £1,100.58 expected, range £252–£1,443.** Verified the mechanism: #H-2892953 (Oura ring, COGS £308) shows £6 expected because it genuinely WAS returned 9 Oct reason R2; £313.72 stands as the bound had it not been.
- **OPEN ASK OF GXO — the reason-code dictionary.** `gxo_inventory_ledger` has type `IA` adjustments with reason codes 770–795 (and `IQ` = putaway), but nothing in the repo decodes them, so a cycle-count GAIN is indistinguishable from a batch re-key (771 books in pairs). Without it we cannot tell whether a short-picked unit stayed on the shelf (cost = £6 handling) or went into someone else's parcel (cost = COGS + £6). Until then "stayed in stock" lives at the LOW end of the range and expected assumes it did not. **Getting that mapping converts the range into a fact and is the single highest-value ask of GXO on the cost side.**

**CORRECTION (22 Oct 2026) — the "Slack is our biggest blind spot" claim above is WRONG.** It came from joining the sheet to our tables on ORDER NUMBER, which mislabels a ticket that exists but was never matched to an order. Re-done on the sheet's `Gorgias Link` ticket id, which is the right key:
- **All 37 of those sheet rows carry a Gorgias ticket id — every one came through Gorgias.** `Flag Source: Slack #customer-feedback` records where a colleague escalated it internally, NOT that it bypassed Gorgias. Do not treat Slack as a missing ingestion channel on this evidence.
- Of the 34 orders: **21 are tickets raised AFTER our feed froze on 12 Oct** (ticket ids all above our ceiling 289568848) — invisible purely because of the dead Snowflake feed, not a blind spot. **0 real gaps below the ceiling.**
- The other 13 we DO hold; we missed them because `gorgias_contacts.order_number` is null and the spine's order number is DIFFERENT from the human's.

**THE REAL PRECISION PROBLEM — order matching is wrong 1 time in 10.** Measured against 1,346 human-verified rows that carry both an order number and a ticket id:
- agree 1,206 (**89.6%**) · **disagree 140 (10.4%)** — we would send GXO the wrong order number.
- By method: regex 964/116 = 89% correct, email 242/24 = 91% correct. Both similar, so the email ladder is not the villain.
- Pattern: ours is often a LATER order for the same customer (`human #H-1682592 / ours #H-1735224`), consistent with matching the customer's most recent order rather than the one complained about; sometimes the customer quotes a different order in their message (`#H-1703155` vs `#H-1708262`, via regex).
- This matters more than a recall gap: telling GXO to investigate an order that was fine is exactly the credibility-destroying error the weekly report exists to avoid. **The sheet's 591 order+ticket pairs are a ready-made test set for fixing it.**

**ORDER MATCHING FIXED (22 Oct 2026, commit e3e8161) — `lib/complaints/orderDisambiguation.ts`.** Chained rule, each measured on the 249 real complaints quoting >1 order: **A** customer grammatically points at one ("my order X", "Ref Order X", "order X was delivered") fix 6/break 0 → **D** the one mentioned FIRST fix 22/break 6 → **B** lowest order number fix 44/break 17. Chained: **wrong 62→34 AND correct 187→215** — strictly dominant, no trade-off. Verified by running the shipped module over the same set (fix 46, break 18).
- **Rules measured and REJECTED, do not retry**: "latest order that shipped before the complaint" = NET **-14** (the complained-about order often is not the most recent received); "abstain when no rule fires" cuts wrong to 10 but correct 187→87.
- Measured accuracy per rule: pointed 26/29 = 90%, first_mentioned 61/68 = 90%, lowest 128/152 = 84%.
- Applied at REPORT BUILD, not ingest — keeps it off a shared path and fixes already-stored tickets. **Follow-up: port into `lib/gorgias/sync.ts` to fix it everywhere.** Note the repick must happen BEFORE `loadOrderLines` or a corrected order has no dispatch lines and drops out of the report (caught in review).

**ACCURACY, MEASURED END TO END (22 Oct 2026, commit 4dbcdf4) against 1,522 human-verified GXO tickets.** The funnel, stage by stage — treat these as the baseline, do not re-derive:
- hold the ticket (EITHER table) **1,470 = 96.6%**
- …and it carries an order number **1,357 = 89.2%**  ← **113 lost here**
- …and it passes the candidate filter **1,337 = 87.8%**  ← 20 lost here
- order number correct (post-fix) **91.7%** (was 89.6%)
- class filter admits **99.0%** of held tickets vs **90.0%** under the old keyword gate — widening that net was worth ~9pp
- mechanism vs human root cause: **5 agree / 5 disagree on 10 cases** — far too small to call a rate; the least trustworthy part of the system.

**I PROJECTED THE CORPUS UNION WOULD ADD ~7pp. IT ADDS 7 TICKETS.** 111 human-verified tickets sit in `gorgias_contacts` and not in the spine, so the UNION lifts the holding rate 89.3%→96.6% — but by the time a corpus row must carry an order number and pass the class filter, it adds 7. I conflated "in the corpus" with "would survive the funnel". Keep the union (it is correct and cheap) but do not expect recall from it.
- Corpus rows are weaker: `gorgias_contacts` has **no `sku`** (affected unit unknown → row costs at the handling floor) and **no `parsed_order_numbers`** (order disambiguation cannot run).
- **New escape hatch that DID pay**: a reason tag containing `gxo issue` now outranks the derived class. The agent named the warehouse outright and we were dropping it on a technicality ("gxo issue, other" derives to class 'other'). Class losses 43→20. Candidate volume 244→266/week.

**THE NEXT REAL CONSTRAINT IS ORDER RECOVERY, not the candidate net** — 113 of 1,522 verified tickets are held but carry no order number, against 20 lost at the class filter. That is where the remaining recall is.

**CODEX REVIEW, 22 Oct 2026 (commit cb84cc7) — found a PII leak I had declared clean.**
- **CRITICAL, now fixed**: the GXO export redacted emails/phones/postcodes/long digits/links but NOT names or street addresses — they are just words. *"Hi, this is Sarah Jones at 12 Acacia Road, London"* passed straight through `item_received_described`, and again inside a CW action that quotes the description back. My own test gave false comfort by putting the name in `rationale`, the one field already excluded. **Lesson: mechanical redaction cannot satisfy a "no PII" requirement — only not sending the prose can.** Now: export names the item by SKU or says "not identified — description held internally"; actions filtered to `GXO:`-prefixed only; the email held to the same rule (it is the artefact that gets forwarded).
- Four more real bugs fixed: returns were looked up on the ORIGINAL order not the re-picked one (stale state, same class as the dispatch-lines bug); COGS loaded only the attributed SKU and the received item fell back to the ORDERED item's cost (a £5 unit billed at £100, and cross-row dependent); `parcel_swap` could fire on candidates with an UNKNOWN container gap (now needs a measurable one — unknown is not evidence, and parcel_swap is what triggers a customer contact); the catalogue matcher counted token occurrences so "zinc zinc" satisfied the two-word rule (now DISTINCT); `lastFullWeek` read today's date in UTC so an early manual re-run on a BST Monday returned the week before last.
- Deleted: `MATCH_MIN_SCORE`/`MATCH_MIN_MARGIN` (unconsulted since the matcher moved to best-overlap-count — they advertised safeguards that did not exist) and the "goods over £100" action text (quoted whole-order retail while the flag beside it is worst-case loss).

**STILL OPEN from that review, ranked**: hold low-confidence order picks instead of exporting `lowest` as fact · absence of a return row is treated as proof the goods were kept, which is unsound for a `missing` line where there is nothing TO return (needs a third state: returned / kept / unknown) · `foreign_stock` rests on lexical absence from the catalogue, which is not proof of another client's stock · a blank `received_item` turns an accepted `wrong_item_shipped` verdict into `short_pick` (pass the fault subtype into mechanism classification) · `duplicate_pick`/adjacency fire off AMBIGUOUS candidate sets · candidates capped at 600 with no total-count check, and swap candidates use an unordered `.limit(1000)` · gate floors rest on n=1 and n=3 for the rare subtypes.

**ORDER RECOVERY (22 Oct 2026, commit 0ced34c) — `lib/complaints/orderRecovery.ts`.** ~5% of warehouse-class complaints a week carry no order number (13 of 269 on w/c 5 Oct); most have a customer email, so their order history is reachable via `HEALF.HEALF_BI.DAILY_KPIS` (EMAIL, ORDER_NAME, DATE). Measured on 62 order-less tickets whose correct order is known:
- their ONLY order before the complaint — 8 decided, **75%**
- their LATEST order before the complaint — 43 decided, **63%**
- **CORROBORATION (shipped): the order whose line contents best explain what the customer wrote, needing ≥2 shared product words AND strictly beating the runner-up — 7 decided, 7 correct.** Abstains on the other 55 by design.
The first two sit below our ordinary order accuracy (91.7%), so adding them would LOWER precision — a recovered row is only worth having if the order is right. A looser ≥1-word variant decides 13/62 at 92% and is available via the `minWords` argument, never the default. **Expect ~1 recovered row a week — real but small; do not oversell it.**

**SNOWFLAKE TRAP, cost me a whole measurement**: the driver returns `DATE` as a **Date OBJECT**, so `String(d).slice(0,10)` yields `"Tue Jul 29 2025…"` and silently never compares against an ISO day. First run read **0 recoverable of 62** and nearly killed the idea. Always `d instanceof Date ? d.toISOString().slice(0,10) : …`.

Recovery degrades silently-but-visibly: Snowflake unavailable → nothing recovered, week still reports, and `funnel.recovery_error` + a line on the tab say so, because a week with recovery switched off otherwise looks identical to a week with nothing to recover.

## Loss, as of 2026-10-22
w/c 5 Oct rebuild: 66 reportable (63 sent — 3 withheld for a tie-broken order number),
expected **£887.93**, range £345.71–£1,432.92. 64 of 66 rows are `recovery: unknown`
because a Monday report is too soon to know if the goods came back — see
[[ref_complaint_return_lag]]. Re-running a settled week (45d+) converts most to evidence.
