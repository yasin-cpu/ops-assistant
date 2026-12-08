---
name: project-sla-tab-v5
description: "/pipeline SLA tab rebuilt 23 Oct 2026 on ship-day-vs-cut-off grading (v5 SQL); hourly refresh, daily Slack digest, backorders excluded, how it was applied"
metadata:
  node_type: memory
  type: project
---

/pipeline SLA tab graded on GXO's real contract since 23 Oct 2026: received before the cut-off on a working day must ship that day, else next working day. Cut-offs: **13:00** for T24 NDD/signed, FedEx Domestic, Amazon EXP (moved from 12:00 on 23 Oct, "takes time to integrate into GXO's system"); **19:00** for RM T48 only (Yasin confirmed T48 is same working day). Amazon STD and FedEx International have no confirmed cut-off, so they stay on working hours. Old hours clock read 99.97%; cut-off grading read ~99.7% (433 vs 41 shipped misses on 90d).

**Why:** the old grading was the wrong rule, counted open-not-yet-due as passes, dropped >5-day-late orders, and labelled a residual as "OOS".

**How to apply:**
- Source of truth is `supabase/patches/2026-10-23b_sla_cutoff_grading_v5.sql` (pipeline_sla_graded → pipeline_sla_summary_v5, cache table pipeline_sla_summary_cache_v5, breaching_orders_json). Re-runnable; the user pastes it into the Supabase SQL editor and ends with `select refresh_pipeline_sla_summary_cache();`. v4 is the fallback, with a yellow "Legacy grading" banner.
- Backordered orders are excluded from BOTH panels: GXO first sees a BACKORDER line, so the wait is not GXO's (225 of 426 "overdue" were backorders; #H-2950313 was oversold, Shopify available -4). Cannot catch "stock arrived but GXO sat on it" without a stock-arrival time.
- Periods window on when GXO received the order (gxo_clock_at), NOT order-placed date, so a day shows the same totals in every period.
- Clock start is still WMS first_seen_at (hourly upload), not true arrival; first_requested_at is null for all rows. `edge_fail_count` flags misses first seen within an hour after a cut-off.
- Refresh is hourly (cron :15); watchdogs in the same route only run 00/06/12/18 UTC because they don't dedupe alerts.
- Daily digest: /api/cron/sla-slack-digest, weekdays 08:30 UK, to the inboundportal-alerts webhook, tags Yasin (U09CPUK8C8J) and Hanif (U08G8GKCA1G); gated by SLA_DIGEST_ENABLED=1. Vercel sensitive vars can't be read back and the local CRON_SECRET doesn't match production, so to force a post use a temporary cron entry with `?force=1`, then remove it.
- Not built: same-day spike alert (needs dedupe state); splits graded on first dispatch (contract unconfirmed); holidays seeded to 2028.

Related: [[ref-gxo-dispatch-cutoffs]], [[project-inbound-portal]], [[ref-supabase-cli-access]].

**25 Nov 2026: WMS first-seen clock under-counts misses at peak.** Re-clocking Yasin's 1,278-order list for 24 Nov on the Shopify "PFS accepted the request" event (read via order `events`, portal app token) turned 648 passes/pendings into misses (507 → 1,141 misses). Median PFS-accept → WMS-seen lag was 5h, so orders accepted before 19:00 looked like post-cut-off arrivals. GXO's PSD is just its order-create date and ignores the cut-off. The fix already exists half-built: `lib/shopify/gxoAcceptanceSync.ts` → `pipeline_gxo_acceptance` (shadow ledger, only 40 rows, idle since 27 Jul); the MV coalesce was meant to flip to accepted_at after a shadow comparison.
