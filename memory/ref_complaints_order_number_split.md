---
name: ref-complaints-order-number-split
description: gorgias order
metadata: 
  node_type: memory
  type: reference
  originSessionId: 60beda0f-f2c9-4e17-a80a-2508167f9e63
---

In inbound-portal's Voice of Customer, complaint order numbers live in TWO tables that disagree:

- `gorgias_complaints` (enriched "spine") — the order-matching pipeline resolves `order_number` here (e.g. `#H-2664329`). The GXO Weekly report + Warehouse root-cause view read this.
- `gorgias_contacts` (gate-true corpus ~93k) — the "All complaints" list + its search read this. `order_number` is **NULL here for ~32% (251/795 in 90d) of order-matched warehouse-attributable complaints**, because resolved order #s are NOT backfilled from the spine.

Symptom this caused (13 Aug 2026): a warehouse-attributable mispick visible on GXO Weekly read "No complaints match" when searched by order # in All complaints, because the order-# search does `order_number.ilike` over the contacts corpus where it's null.

WHY the corpus order_number is null: contactsSync sets `gorgias_contacts.order_number` ONLY from a regex over the customer's message thread (contactsSync.ts ~L131-133). Contact-form / WhatsApp / agent-resolved orders where the customer never typed the order # → null, permanently. The spine's order # comes from a separate richer matching pipeline (BI order-feed, email→order, operator pick) and is NEVER written back to contacts. No standing job reconciles them, so it does NOT populate eventually. Also: contactsSync UPSERTS order_number every reprocess, so a naive corpus backfill can be clobbered on re-sync.

Fixes applied (all display-time reads of the spine, no corpus mutation):
- Search: [app/api/admin/customer-contacts/list/route.ts](inbound-portal/app/api/admin/customer-contacts/list/route.ts) bridges spine ticket_ids into the order-# search (union into predicates, same pattern as SKU path).
- Display: same route coalesces `order_number: contacts ?? spine` (spine already fetched for the page's tickets) so the ORDER # column shows the resolved value instead of "—".
There ARE untracked `scripts/_contacts_order_backfill_*` files from ANOTHER session exploring the data-backfill route — leave them alone; the display-time coalesce is compatible with a later backfill.

Order-number RECOVERY investigation (14 Aug 2026, Claude+Codex, verified in prod):
- The no-order rate is mostly a SETTLING artifact, not permanent. Warehouse-attributable no-order share by age: <7d = 25%, 7-14d = 5.3%, 14-30d = 4.3%, 30-90d = 3.9%. Most fresh no-order complaints get an order # within ~a week via the Snowflake DAILY_KPIS email→order recovery in lib/gorgias/sync.ts (NOT from message text). Permanent unrecoverable rate ≈ 4%. So a 7d GXO report's "25% held out" overstates the true gap — split disclosure into leading-edge (<7d, likely to resolve) vs settled.
- Email→order matching is NOT dead — it lives in SNOWFLAKE `HEALF.HEALF_BI.DAILY_KPIS` (EMAIL, ORDER_NAME, DATE, SKU), used by lib/gorgias/sync.ts `resolveByEmail()` (Phase B, 30-day window, exactly-1→match / >1→email_order_candidates, plus 4 disambiguation rules). Only the SUPABASE mirror `shopify_orders` has email stripped (Shopify protected-customer-data policy removed email/customer.id from lib/shopify/bulkOperations.ts) — irrelevant to matching.
- SHIPPED 14 Aug 2026: added recovery rule #5 to processBatch — guarded 45-day "second look". Fires only when rules #1–#4 leave a ticket unmatched with no in-window candidates; accepts only if the email has EXACTLY ONE order in 45d AND it's confirmed shipped (shopify_fulfillments status='success'); tagged order_match_method='email_45d'. Recovers ~3/32 of the settled no-order cohort, zero mis-fires, no regression (Codex-validated against DAILY_KPIS). Go-forward as sync reprocesses, not a retroactive backfill.
- Why the rest stay unrecoverable (measured, settled 90d cohort of 32): 8 no email on complaint, 9 email-not-in-DAILY_KPIS (contact-form email ≠ order email), 6 multi-order-ambiguous (no product signal to disambiguate — no-order rows have 0 SKU). Best remaining lever = capture order#/email at contact time (CX macro, esp. WhatsApp).
- Fuzzy name/date/SKU matching not viable: no-order complaints have no sku/sku_candidates; shopify_fulfillments.name is an order label like "#1001.1", not a recipient name.
- Small precise win available: cw_feedback.order_number (human-entered, join on gorgias_ticket_id::text = ticket_id) backfills ~3/52 no-order (90d) that have no other signal.

Attribution LATENCY investigation (14 Aug 2026, Claude+Codex, no code changed — user took findings only):
- Root bottleneck is UPSTREAM Snowflake freshness, not our cron cadence. `HEALF.HEALF_BI.FCT_GORGIAS__TICKETS` (what runComplaintsSync ingests new complaints from) was ~15h stale / refreshes ~daily — 445 same-day tickets missing at sample time — while `FCT_GORGIAS__MESSAGES` is ~2h fresh, `LOGISTICS_KPI_MODEL` ~10-13h, `DAILY_KPIS` same-day. So there's a ~15h+ floor before our pipeline can even see a complaint; running complaints-sync/sku-pick more often can't beat it.
- Cron cadence today: complaints-sync DAILY 07:30 (incremental sync + runComplaintsRematch leading-edge re-match, both once/day), complaints-sku-pick DAILY 08:25, contacts-sync 08:10+20:10, shopify-orders-bulk + fulfillments every 15min.
- runComplaintsSync is cheap/idempotent (cursor on UPDATED_DATETIME+ticket_id, ~289 tickets/18s, operator_assigned lock). Safe to run hourly IF ticket table were fresh; keep rematch daily; sku-pick every 2-4h with a smaller cap to bound Snowflake+Anthropic cost.
- Attribution-by-age (Supabase, healthy): ~90% order_matched and ~63-71% has_sku within 1 day. The "2-4d dip" (42% sku) is an ARTIFACT of one anomalous day (10 Aug WhatsApp burst: 74% no order token, many no email), not settling lag.
- Fixes ranked: (1) get BI team to refresh FCT_GORGIAS__TICKETS intra-day → floor ~15h→~2h, no risky code; (2) then bump complaints-sync to hourly/2h (decouple rematch to daily) → ~2-3h end-to-end; (3) if BI can't be fixed, build a "fast lane" seeding same-day tickets from FCT_GORGIAS__MESSAGES (~2h fresh) + enrich metadata later — moderate effort/risk.

Also note (same family, per project CLAUDE.md): `gate_rationale` lives on `gorgias_contacts`, NOT `gorgias_complaints`; `summary` is a column on `gorgias_complaints` but almost never populated (~2%); `excerpt` is populated but noisy. Clean one-liner priority = gate_rationale → subject → excerpt. Related: [[project_complaint_dashboard]].

Order-level complaint STATUS resolver (23 Sep 2026, shipped to main as c551e1b — `lib/complaints/orderComplaintStatus.ts` + `.test.ts`, 11 tests). Answers "does this order have a live complaint?". Measured facts behind it, all 90-day window:
- Union coverage: contacts 32.9% order-linked, complaints spine 89.0% of its narrower set, **joined on ticket_id = 51.3%** of gated complaints (10,611/20,671 across 9,599 orders). The resolver reads BOTH spines and merges per ticket, including a step-3 pass that fetches contacts rows BY ticket_id for orders only the regex spine carries — that path is live and common on fresh tickets.
- Join on DIGITS only. 3,336 of 3,552 apparent order disagreements were the `#` prefix alone (contacts stores `H-2547884`, complaints `#H-2547884`); only 216 (6.1%) are genuine conflicts.
- **Status conflicts: `gorgias_contacts` was fresher in 235 of 235 cases** (234 = "closed in contacts, still open in complaints"). Gate row wins a tie, but the resolver decides on later `source_updated_at` defensively.
- **"open" ≠ being worked: 979 of 1,998 open tickets are >90d old** (472 of them complaints). Hence ACTIVE_MAX_AGE_DAYS=90 — past it a ticket is `stale_open`, not `active`; `open_tickets` keeps the uncapped Gorgias truth.
- `status` is only ever open|closed (601,121/1,998 all-time), and is perfectly consistent with `closed_at` — zero rows disagree either way.

**Gorgias mirror is a DAILY batch holding data only to END OF PREVIOUS DAY.** Every `contacts-sync` run's max `source_updated_at` lands at 23:5x the prior night (8.1h, 8.9h, 8.4h, 8.2h, 8.1h lag on consecutive days). So ticket status is "as at last night", never live — `getComplaintsAsOf()` exposes the watermark so surfaces stamp it. A genuinely live flag needs the Gorgias REST API, not the mirror. **Consequence: the 20:10 `contacts-sync` cron is effectively dead** — it returns 3–6 rows because the mirror hasn't moved since the 08:10 run. Candidate to drop or reschedule.

Resolution-time data that DOES exist (asked 23 Sep 2026): `gorgias_complaints.resolution_hours` (Snowflake created→closed datediff, 95.9% coverage, median 14h) and `closed_at - created_at` on contacts (98.6%, median 8.1h / p90 95.2h — the two differ because the denominators differ). Surfaced in CxQueue + ComplaintsBrowser but NOT on VocOverview. CX-ownership fields (`assignee_*`, `tags`, `messages_count`) only start **July 2026** — ~0 before, 100% from Aug — so no trend before then. NOT available anywhere: true first-response time (`last_received_message_at` is the last INBOUND message, and the FRT tags are point-in-time state, not timestamps), CSAT/survey scores, and resolution OUTCOME (refund/replacement/goodwill is captured nowhere; `returns` is a GXO feed with no ticket link).
