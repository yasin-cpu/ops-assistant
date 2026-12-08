# Journal

Running record of what's open, flagged and decided. Newest first in each section.
Format: `YYYY-MM-DD — item — evidence — owner`.

## Open

- 2026-12-08 — Dashboard order-flow banner ("524 orders haven't reached GXO's WMS") is a known false positive: PFSweb WebFOCUS report emails have been delayed since peak, but orders are reaching GXO (Yasin, 18:00 UTC). Pipeline file 17:17 UTC newest order #H-3197607 placed 13:14 UTC. Don't flag it as an incident; flag only if Yasin says orders have actually stopped — Yasin/GXO
- 2026-12-08 — LMNT-VP batches 217260111 / 218260111 (2,268 units on 218) share expiry 9 Sep 2027 and plates from the same receipt day (~26 Nov); possible mis-key, unverified — timing test run 17:10 UTC: all 8 pallets first seen in r_receipts 26 Nov 18:53–27 Nov 02:59, 218 plates interleaved with 217 plates (same delivery window), but no PO/ledger receipt row found for ~7k units, so not provable; needs pallet label (BAY25 0505/0905) or LMNT packing list — Yasin
- 2026-12-08 — Portal reply link (slack-reply) fails from the cloud routine (proxy 403, then 502 at 17:16 UTC); falling back to the Slack connector — Yasin/Claude. Update 2026-12-08 ~17:28 UTC: link worked (ok:true), so intermittent
- 2026-12-08 — Yasin asked for short-dated snacks for head-office brand day; answered in thread (gxo_stock_snapshots 8 Dec + sku_velocity 28d). Top picks: RX-MPVP-S-B 66 units expiring 10 Dec (needs a GXO pull this week if wanted), RX-CC-1B 217, LOCL-CCC-1GWP 360, COS-RASP-20 ~96 surplus. Awaiting his choice; any GXO pull request is a draft for his approval — Yasin
- 2026-12-08 — CRITICAL: `wms-order-flow-watch` erroring "statement timeout" since 2026-12-07 13:30 UTC, never alerted (watchdog_incidents.alerted_at null); dead-order-processor detector likely blind — Yasin
- 2026-12-08 — `inventory-daily-pfs` (Snowflake netted stock) stale, newest stock day 64.5h at 16:30 UTC; opened 12:00 UTC (watchdog_incidents) — Yasin
- 2026-12-08 — Bell backlog >7 days: short_dated 111, inventory_holds 61, inbound_issues 49 (assistant_findings notifications:*) — Yasin
- 2026-12-08 — 'Assistant findings ledger' stale "no runs recorded" at 16:30; ledger wrote events 16:37 so patch looks applied; expect to clear — verify next run
- 2026-12-08 — Findings ledger shipped (portal dbf5aca, cron every 30 min) but patch `supabase/patches/2026-12-08a_assistant_findings.sql` must be pasted into the Supabase SQL editor; until then the watchdog will flag 'Assistant findings ledger' stale — Yasin
- 2026-12-08 — Assistant build remaining: cloud routines (event wake-up via ASSISTANT_WAKE_URL/TOKEN, daily, weekly), Slack delivery to Yasin — Yasin/Claude

- 2026-12-08 — Holds clears aren't recorded: `inventory_holds` is replaced per upload and `inventory_holds_first_seen` pruned to current rows; Yasin's "holds cleared this week" answered with net movement only (243→254→256→254, upload log). Proposed append-only `inventory_holds_cleared` diff log — awaiting Yasin's go-ahead — Yasin/coding session
- 2026-12-08 — Yasin asked to retry "using stock files": `gxo_stock_snapshots` is SKU+batch, no lot_status, so holds not identifiable (17 fully-held batches vs 254 holds). Exact answer = Snowflake `STOCK_ON_HAND_WITH_LOT_EXPIRY_GXO_REPORT` LOT_STATUS_CODE diff day-over-day (latest RUN_ID/day); no Snowflake access from cloud routine — needs a coding session. Re-checked 17:34 UTC: snapshots also count held stock as available (APEN-BO-180 batch 0725: 20 held in inventory_holds, snapshot 20 on hand / 20 available, 5–8 Dec), so a snapshot diff can't see holds at all. Slack-reply link worked this time — Yasin/coding session

## Decisions

- 2026-12-08 — Build a persistent assistant on existing knowledge (CONTEXT.md, memory, followups, traps, git, portal MCP) rather than ea-setup's blank-slate interview — Yasin wants it up to speed from day one
- 2026-12-08 — Alerts fire on change (open / worsen / overdue), not as a daily digest; daily brief is silent when nothing changed — avoids alert fatigue (Codex's recommendation, agreed)
- 2026-12-08 — Private repo for assistant + memory — memory holds notes on colleagues and suppliers that shouldn't sit in the shared portal repo

## Closed

- 2026-12-08 — Portal MCP blocked by Vercel AI-bot firewall — fixed; Hanif's token from 7 Dec 16:29 last used 8 Dec 15:48
