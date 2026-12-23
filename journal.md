# Journal

Running record of what's open, flagged and decided. Newest first in each section.
Format: `YYYY-MM-DD — item — evidence — owner`.

## Open

- 2026-12-09 — Vercel production `SLACK_ORDER_FLOW_WEBHOOK_URL` is set but EMPTY (deduced: only the order_flow channel logs "no webhook", and with `??` an unset var would have fallen through to the alerts webhook, which works). Code now falls back (portal 9add049), so order-flow alerts go to the general alerts channel until Yasin either sets the var to the "Order Processor Health" webhook or deletes it. With the PFSweb delay, expect "STILL STALLED" reminders there every 15 min while the detector reads <84% — Yasin

- 2026-12-08 — Dashboard order-flow banner ("524 orders haven't reached GXO's WMS") is a known false positive: PFSweb WebFOCUS report emails have been delayed since peak, but orders are reaching GXO (Yasin, 18:00 UTC). Pipeline file 17:17 UTC newest order #H-3197607 placed 13:14 UTC. Don't flag it as an incident; flag only if Yasin says orders have actually stopped — Yasin/GXO
- 2026-12-08 — LMNT-VP batches 217260111 / 218260111 (2,268 units on 218) share expiry 9 Sep 2027 and plates from the same receipt day (~26 Nov); possible mis-key, unverified — timing test run 17:10 UTC: all 8 pallets first seen in r_receipts 26 Nov 18:53–27 Nov 02:59, 218 plates interleaved with 217 plates (same delivery window), but no PO/ledger receipt row found for ~7k units, so not provable; needs pallet label (BAY25 0505/0905) or LMNT packing list — Yasin
- 2026-12-08 — Portal reply link (slack-reply) fails from the cloud routine (proxy 403, then 502 at 17:16 UTC); falling back to the Slack connector — Yasin/Claude. Update 2026-12-08 ~17:28 UTC: link worked (ok:true), so intermittent
- 2026-12-08 — Yasin asked for short-dated snacks for head-office brand day; answered in thread (gxo_stock_snapshots 8 Dec + sku_velocity 28d). Top picks: RX-MPVP-S-B 66 units expiring 10 Dec (needs a GXO pull this week if wanted), RX-CC-1B 217, LOCL-CCC-1GWP 360, COS-RASP-20 ~96 surplus. Awaiting his choice; any GXO pull request is a draft for his approval — Yasin
- 2026-12-09 — Update 07:55 UTC: wms-order-flow-watch marked overdue by ledger (event #7, 8 Dec 17:07), still open ~42h; inventory-daily-pfs now 79.5h stale; short_dated backlog 107 (was 111). Flagged to Yasin in Slack 9 Dec.
- 2026-12-08 — `inventory-daily-pfs` (Snowflake netted stock) stale, newest stock day 64.5h at 16:30 UTC; opened 12:00 UTC (watchdog_incidents) — Yasin
- 2026-12-08 — Bell backlog >7 days: short_dated 111, inventory_holds 61, inbound_issues 49 (assistant_findings notifications:*) — Yasin
- 2026-12-08 — Findings ledger shipped (portal dbf5aca, cron every 30 min) but patch `supabase/patches/2026-12-08a_assistant_findings.sql` must be pasted into the Supabase SQL editor; until then the watchdog will flag 'Assistant findings ledger' stale — Yasin
- 2026-12-08 — Assistant build remaining: cloud routines (event wake-up via ASSISTANT_WAKE_URL/TOKEN, daily, weekly), Slack delivery to Yasin — Yasin/Claude

- 2026-12-08 — Yasin asked to retry "using stock files": `gxo_stock_snapshots` is SKU+batch, no lot_status, so holds not identifiable (17 fully-held batches vs 254 holds). Exact answer = Snowflake `STOCK_ON_HAND_WITH_LOT_EXPIRY_GXO_REPORT` LOT_STATUS_CODE diff day-over-day (latest RUN_ID/day); no Snowflake access from cloud routine — needs a coding session. Re-checked 17:34 UTC: snapshots also count held stock as available (APEN-BO-180 batch 0725: 20 held in inventory_holds, snapshot 20 on hand / 20 available, 5–8 Dec), so a snapshot diff can't see holds at all. Slack-reply link worked this time — Yasin/coding session

- 2026-12-11 — 07:55 UTC run: no new ledger events since #10; only the 3 bell-backlog findings open (inventory_holds 61, short_dated 112 (was 97 on 10 Dec), inbound_issues 52 (was 50)); drift is rolling-window noise, nothing posted.

- 2026-12-12 — 07:55 UTC run: no ledger events since #10; same 3 bell-backlog findings open (inventory_holds 61, short_dated 99 (was 112), inbound_issues 49 (was 52)); easing, nothing posted.

- 2026-12-13 — 07:55 UTC run: no ledger events since #10; same 3 bell-backlog findings, counts unchanged (inventory_holds 61, short_dated 99, inbound_issues 49); nothing posted.
- 2026-12-14 — 07:55 UTC Monday run: no ledger events since #10; same 3 bell-backlog findings (inventory_holds 61, short_dated 102 (was 99), inbound_issues 49). Cloud run can't read the portal repo, so code/traps/followups/cron/advisory checks skipped (said so in Slack). Posted weekly note with 1 proposal: clear/route or re-threshold the bell backlogs.
- 2026-12-15 — 07:55 UTC run: no ledger events since #10; same 3 bell-backlog findings (inventory_holds 61, short_dated 113 (was 102), inbound_issues 57 (was 49)); slow upward drift, no new/worse event, nothing posted.
- 2026-12-16 — 07:55 UTC run: ledger events #11–13 (15 Dec 17:07 UTC) marked the 3 bell-backlog findings overdue (168h). Counts: inventory_holds 61, short_dated 121 (was 113), inbound_issues 54 (was 57). Posted one Slack note (overdue = change); repeat only if worsens/new.
- 2026-12-17 — 07:55 UTC run: no ledger events since #13; same 3 bell-backlog findings, counts unchanged (inventory_holds 61, short_dated 121, inbound_issues 54); no open watchdog_incidents. Note: findings last_seen_at reads 16 Dec 09:37 UTC (~22h old) though watchdog is healthy at 07:30 — probably only updates on change; unverified. Nothing posted.
- 2026-12-18 — 07:55 UTC run: no ledger events since #13; same 3 bell-backlog findings, counts unchanged (inventory_holds 61, short_dated 121, inbound_issues 54); no open watchdog_incidents. findings last_seen_at still 16 Dec 09:37 UTC (~46h) while watchdog shows no incident — still unverified whether it only updates on change; worth a check in a coding session. Nothing posted.
- 2026-12-19 — 07:55 UTC run: no ledger events since #13; same 3 bell-backlog findings, counts unchanged (inventory_holds 61, short_dated 121, inbound_issues 54); no open watchdog_incidents. findings last_seen_at still 16 Dec 09:37 UTC (~70h). Nothing posted.
- 2026-12-20 — 07:55 UTC run: no ledger events since #13; same 3 bell-backlog findings, counts unchanged (inventory_holds 61, short_dated 121, inbound_issues 54); watchdog_incidents newest rows all healthy (07:30 UTC). findings last_seen_at still 16 Dec 09:37 UTC (~94h). Nothing posted.
- 2026-12-21 — 07:55 UTC Monday run: NEW `trace-feed-inbound` stale 56.5h (watchdog_incidents, opened 21 Dec 01:30 UTC, alerted, unresolved at 07:30); cause unverified (check GXO receipt emails / n8n) — Yasin. Same 3 bell-backlog findings, counts unchanged (61/121/54); no new ledger events since #13. Posted brief + weekly note (code checks skipped, no repo access) + 1 proposal (clear/re-threshold bell backlogs).
- 2026-12-22 — 07:55 UTC run: `trace-feed-inbound` resolved 21 Dec 23:30 UTC (watchdog_incidents, healthy, last refresh 8.5h) — closes the 21 Dec flag. `wms-order-flow-watch` blipped 21 Dec 15:30–16:00 UTC (alerted, self-resolved). No watchdog incident open; no ledger events since #13; same 3 bell-backlog findings, counts unchanged (61/121/54). Nothing posted.
- 2026-12-23 — 07:55 UTC run: no ledger events since #13; same 3 bell-backlog findings, counts unchanged (61/121/54); no non-healthy watchdog_incidents. Nothing posted.

## Decisions

- 2026-12-09 — B2B fulfilment cost: Yasin chose not to raise the 27 "B2B shipping" orders that went Royal Mail with GXO for now.

- 2026-12-09 — The assistant may apply schema patches (already in migration.sql) via the Supabase CLI once Yasin approves each one. No data writes and no db push (Yasin). Reason: the connector OAuth needs an org Owner/Admin; the CLI runs as his own login.

- 2026-12-08 — Build a persistent assistant on existing knowledge (CONTEXT.md, memory, followups, traps, git, portal MCP) rather than ea-setup's blank-slate interview — Yasin wants it up to speed from day one
- 2026-12-08 — Alerts fire on change (open / worsen / overdue), not as a daily digest; daily brief is silent when nothing changed — avoids alert fatigue (Codex's recommendation, agreed)
- 2026-12-08 — Private repo for assistant + memory — memory holds notes on colleagues and suppliers that shouldn't sit in the shared portal repo

## Closed

- 2026-12-11 — Applied approved patch `2026-12-11a_inbound_pallets_estimate.sql` (Yasin approved in chat) via `npx supabase db query --remote -f … --yes`; read-only function, no data change. Verified via PostgREST with paging: 2026 = 15,348 PO-week rows, ~5,857 est. pallets, 0 'Unknown' vendor. Backs the new Inbound Deliveries → Pallets tab (portal ef2a099): product m³ ÷ 0.64 m³/pallet, calibrated on 124 Jan–Jul deliveries with GXO actual pallets (146.3 m³ / 229 pallets); monthly within ~±20% of GXO's own counts Feb–Jun, July over (672 vs 436). POSM excluded. Also POSM Usage tab with monthly view (portal 179f1ce). Both for Jeremy's 9 Dec ask (Hanif's group DM); reply to Jeremy still to send — Yasin

- 2026-12-10 — GXO resent the missing "PO Receipt Today w/ Lot Expiry Ref" files (Chad, 10 Dec 07:41 UTC, 11 xlsx, one day each). Loaded 9 days via `scripts/load-receipts-file.mjs` (trace feed, date=auto replaces each date): 23 Sep 613 rows / 7,382 units (was a partial 424 / 5,162), 25 Sep 478 / 7,962, 28 Sep 293 / 8,447, 30 Sep 406 / 70,657, 2 Oct 613 / 8,300, 7 Oct 733 / 10,326, 8 Oct 919 / 15,188, 13 Oct 936 / 21,354, 1 Dec 1,156 / 21,105. 2 and 3 Dec resends matched trace_inbound exactly (882 / 614 rows), so not reposted. Worked examples now in trace_inbound with exact qty (BABI-O3-CAP 1,992 on 1 Dec; PE-MAG-G-360 1,464 on 13 Oct; PE-MAG-G-90 1,032 on 28 Sep; LMNT-LS 672 on 25 Sep). The "HealfOps received, nothing in the GXO file" tile (899 / 63,638) has not been re-read live (portal sign-in); expected residual is the HTAB-RASP-6 HealfOps duplicate (~13,150), blank-PO receipts (~1,785) and ~365 unexplained. Open with GXO: alerting on failed report sends, and receipts booked with GXO PO 0 since 27 Nov.

- 2026-12-10 — Ledger events #9/#10: `inventory-daily-pfs` resolved 9 Dec 09:07 UTC and `wms-order-flow-watch` resolved 9 Dec 14:07 UTC (assistant_finding_events). Both open items below superseded. 10 Dec 07:55 run: only the 3 bell-backlog findings remain open, all easing (inventory_holds 61, short_dated 97 (was 111), inbound_issues 50); no new/worse, nothing posted.
- 2026-12-09 — "wms-order-flow-watch timeout" wasn't a live fault: one statement timeout 7 Dec 13:30; the cron recovered next run (96 checks/day since, last_error null). The watchdog incident stayed open because its alerts for channel order_flow were dropped ("no webhook", Vercel logs every 30 min), and recovery only resolves once the message delivers. Same logs: the detector's own "Orders are NOT reaching GXO WMS" (9 Dec 11:30) and "STILL STALLED" alerts were dropped too. Also IC sheet alerts rejected 400 invalid_blocks 4x on 9 Dec; sendSystemAlert now caps text at 3,000 chars and makes relative links absolute. Portal 9add049.

- 2026-12-09 — Holds-cleared log (Yasin approved): table `inventory_holds_cleared` patch 2026-12-09a applied via CLI; portal 039f95b records each (sku, hold_type, lot_sn) leaving the GXO holds file with first_seen_at, last qty/location/batch and moved_to_hold_type. Deployed READY. First rows appear at the next holds upload; not yet verified with real data.
- 2026-12-09 — Silent query errors sweep (Yasin approved): portal 9a00911. 17 paged reads now throw instead of returning partial data; anomaly detectors throw by default, 11 unchecked reads check .error, the FEFO rpc no longer returns [] on failure. Each failed section shows "Couldn't load — not an all-clear" plus a banner on Stock Anomalies. Deploy was building at time of writing. Expect some cards to show a real error that used to read 0.

- 2026-12-09 — po_cancellations: Yasin chose to remove local soft-cancel and use HealfOps (completion_status=Cancelled). Portal 5c0845b: route deleted; /pos and Management Overview PO ageing now match GXO <SUP>-UK-<rest> → PO-<rest> exactly (13 open GXO refs cancelled). The PO-ageing tile had been null because fetchAll threw on the missing table. Deploy was building at time of writing.

- 2026-12-09 — B2B fulfilment cost answered from Shopify b2b-* tags: 202 GXO-dispatched orders, £2,272 (£11.25/order, allocated P&L cost, not a tariff); b2b-COGS 175 orders £1,939, 42% went RM. Detail in notes/b2b-fulfilment-cost.md (uncommitted: lists order numbers).

- 2026-12-09 — The four unapplied Supabase patches are applied, by me via `npx supabase db query --remote -f … --yes`, on Yasin's go-ahead: notification_teams (2 members; relab_lost_revenue + copack_aged → Relabelling team), complaint_cohort_rate (search_path hardening added first, portal 9d72e52, because CREATE OR REPLACE would have dropped it on sold_quality_report_cohort), ic_sheet_changes, ic_sheet_snapshot. Verified: PostgREST 200 on every new table/column + rpc complaint_lag_profile; runSchemaCheck against live returned drift=false, 254 tables, 10:00 UTC. To watch: complaint-order-dates cron should stop failing; IC sheet sync seeds on its next run, and sheet_seen_at will be null until then.

- 2026-12-09 — 'Assistant findings ledger' stale flag resolved 8 Dec 17:07 UTC (assistant_finding_events #8); patch applied
- 2026-12-08 — Stuck-holds card always read 0 (selected non-existent inventory_holds.created_at) — fixed portal 630d568
- 2026-12-08 — Schema-check never reported missing tables (supabase-js HEAD on a missing table = 204, no error) — fixed portal aa94a1c; trap A12 added
- 2026-12-08 — Mass Balance "outbound missing batch" drill always errored (shipment_lots.desc1) — fixed portal aa94a1c
- 2026-12-08 — Portal MCP blocked by Vercel AI-bot firewall — fixed; Hanif's token from 7 Dec 16:29 last used 8 Dec 15:48
