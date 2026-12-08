---
name: ref_portal_map
description: Whole-portal map as of 8 Dec 2026 — sections, page usage (Vercel 30d), users, cron spine, where CONTEXT.md is stale
metadata:
  type: reference
---

Snapshot taken 8 Dec 2026 for holistic review with Yasin. Re-pull usage before quoting it.

**Scale:** 98 pages, 416 API routes, 73 Vercel crons. 63 users in `allowed_emails`: 2 admin,
~43 manager, 11 ops, 6 gxo (GXO staff have logins).

**Nav (lib/nav.ts) — sections:** Logistics Dashboard (home = HomeLaunchpad + collapsed Management
Overview + "Data & imports" uploads) · Stock (Stock, Inventory Holds, Awaiting Putaway, Anomalies,
Inventory Adjustments, Stock Pulls, Item Dimensions, POSM) · Holding Locations (ALL/R/HEALF/COPACK/
MEZZ/RETURNS/INVESTIGATION) · Inbound Deliveries (+ Inbound Forecast, GXO SLA) · Purchase Orders
live (+ Open POs, Priority POs) · Inbound Issues (+ Supplier Conformance) · IC Requests · Lookup
(/isf-search) · xRef Audit · Mass Balance (/trace) · Supplier Issues · Pipeline · Cancellation
Requests · Voice of Customer (+ Returns) · P&L (12 subpages) · separate sidebars for Relabelling
(incl. 12 HALO subpages) and EU (Active Ants, 7 pages) · All tools · Data Sources. Velocity section
retired 7 Oct 2026.

**Usage, 8 Nov–8 Dec 2026 (Vercel Analytics, pageviews by requestPath, prod):** top = /cancellations
766, /dashboard 634, /stock 626, /isf-search 370, /raise 283, /purchase-orders 257, /pipeline 234,
/relabelling/stock-pull 197, /relabelling/lost-revenue 173, /holding-locations 135. Long tail: 11 of
12 P&L subpages ≤13 views; HALO subpages 0–10; /stock-anomalies 10; /data-sources 1. Zero views:
/book, /goods-in, /customer-contacts, /complaints/qa-review, /supplier-claims, /notifications,
/pnl/flags, /pnl/recovery, /pnl/variance, /pnl/weekly, /relabelling/halo/on-hold, /relabelling/halo/stages,
/supplier-conformance/offenders, /inbound-forecast/report. Caveat: ?tab= views count under the base path.

**Cron spine:** high-frequency syncs (HALO 2 min, assistant inbox 2 min, Shopify orders/fulfilments/
stock 10–15 min, healfops 30 min, watchdog 30 min); 17:00–17:40 UTC stock-file chain (lot-batch-map
→ stock-snapshots → plate-routes → fefo-refresh → expiry-writeoffs); 06:00–09:00 UTC morning chain
(invariant-tests, schema-check, complaints sync/classify, cost-sync, digests, IC email 09:00/10:00).

**Known gaps found during review:** CONTEXT.md §4 lists ~25 of 98 pages and §5 omits most newer
tables, so it's stale as an operational bible. The connector's `data_sources` dataset returns 401.
A watchdog incident with `fingerprint pending:error` never alerted (wms-order-flow-watch, 7 Dec).

See [[project_inbound_portal]], [[feedback_portal_ui_consistency_not_redesign]], [[feedback_keep_portal_page_names]].

**Live walk, 8 Dec 2026 ~18:00 UTC (as Yasin, admin):**
- Freshness strip: DWOR as at 24 Nov (stale), Putaway 7 Dec, Open POs 05:32, Receipts 00:00. Inbound
  Deliveries' GXO record CSV was last uploaded 28 Jul; the page now runs mainly on the 2,546
  supplier-portal bookings.
- The same name shows different numbers: "Open stock anomalies" is 3,692 on the dashboard but
  "Stock anomalies" is 606 on /stock. "COPACK stale" is 425 lots on the dashboard but "COPACK stuck"
  is 16 items on /stock-anomalies.
- The Stuck-holds card read 0 because the detector selected a non-existent `inventory_holds.created_at`
  and fetchAll swallowed the error. Fixed in portal 630d568. fetchAll's default swallow-on-error in
  lib/anomalies/detectors.ts may hide more of these.
- Slow at 18:00: /api/gxo-sla 27s, plus Lookup panels, Mass Balance, Inbound Forecast, VoC, Supplier
  Issues, EU and Data Sources all past their "usually 2s". Cause not verified.
- Label drift: home card says "ISF Search" (renamed Lookup 26 Oct); Holding Locations sits under OPS in
  the main nav but RELABELLING in its own sidebar and eyebrow; /pipeline titles itself "Order Status"
  (eyebrow OPS) while the nav lists it as Pipeline under Customer Wellbeing; /stock has two tab rows.
- P&L w/c 30 Nov: £204.3k, shown as 82.1% adverse to flex on total, per order AND per unit alike
  (looks like a flex-basis problem rather than real overspend; unverified); 1,274 unmapped lines.
- Expired Hold contains batches with future expiries (e.g. MMT-GFWPIP-C, Apr 2028, at COPACKMEZZ), so
  GXO's "Expired" means "under their minimum-life rule", not literally expired; worth confirming.
