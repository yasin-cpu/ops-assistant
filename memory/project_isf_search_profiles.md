---
name: project-isf-search-profiles
description: /isf-search rebuilt 23 Oct 2026 as a one-stop SKU/supplier profile page; questions table isf_questions needs the patch applied by hand
metadata:
  node_type: memory
  type: project
  originSessionId: 9f4fb39f-c5c7-4142-9dab-79686c5c354b
  modified: 2026-10-23T14:05:45.380Z
---

Yasin wanted /isf-search to be "the one stop shop" for any question about a SKU or supplier (commit 6f28b44, 23 Oct 2026, pushed to main).

- Data layer: `lib/isf/profile/{shared,sku,supplier,resolve}.ts`; routes `/api/isf-search/{resolve,sku,supplier,questions}` (part= per section, all fetched in parallel by the page). UI in `components/isf/`. The old record search moved unchanged into `components/isf/RecordSearch.tsx` (the ?q= / PO view).
- Relabelling state per batch: HALO completed → in process → at COPACK → COPACK ledger → "not relabelled" only when the SKU is on Products-to-Send ([[project-missed-relabelling-detector]]).
- Product page link = `https://healf.com/products/{handle}` (www 301s there).
- **Pending:** `supabase/patches/2026-10-23d_isf_questions.sql` must be pasted into the Supabase SQL editor; until then the Questions panel says it isn't switched on.
- **Not visually verified:** local dev needs a magic-link login and a middleware bypass was (rightly) refused, so the UI was checked by typecheck + build + live-data runs of every loader only. Ask Yasin to sign in to the preview pane if a visual pass is needed.

**Receipt investigator (commit 6152f18, 23 Oct 2026):** `?receipts=PO-1,SKU,…` — `lib/isf/profile/receipts.ts` + `components/isf/ReceiptInvestigator.tsx`. Per-receipt events come from `trace_inbound` (GXO file); HealfOps only has cumulative received + last_received_at. Gotchas baked in: GXO books child POs to the PARENT, and `trace_inbound.po_key` drops the H of `PO-H-…` (po_number `UK-H-…` keeps it) → family read from po_number. Wrong-PO rules must only fire when the PARENT PO is in HealfOps — old parents known only via a child made false "not on PO"/"before PO raised" flags (PO-93663). Feed gaps = weekdays not in any successful trace_feed_upload_log.cleared_dates.

**ISF + complaints (commit 6eb7874):** `lib/isf/profile/issues.ts`, `/api/isf-search/issues?scope=sku|supplier|open`, `components/isf/IssuesTogether.tsx`. "ISF area" = the `issues` table (no ISF WMS location exists). ISF lot numbers are ~never filled (19/3,315) → link complaints via complaint order → shipment_lots batch → trace_inbound PO → ISF on that PO. Complaints = qc_complaint_skus(in_scope) + gorgias_complaints spine (Feb 2025+); supplier_issue_candidates only from 25 Jul 2026. VV = `xref_items.vv_alt` (latest imported_at; table is 2.4M rows of daily snapshots).

**Open orders (commit ba33c7d):** `lib/isf/profile/orders.ts`. Yasin's model, confirmed by data: an order is pushed to GXO only when there's stock, so it's in ONE place — waiting on Shopify (unfulfilledQuantity>0), with GXO (Shopify IN_PROGRESS, unfulfilled 0), backordered at GXO (sent, no stock; still "in progress" on Shopify), or REQUEST_DECLINED. Shopify `sku:` order search matches loosely (MMT-CRE finds MMT-CRE-EU5) → filter lines exactly. `fulfillmentOrders` is ACCESS_DENIED for the portal app. Order lookups by `name:'#H-…'` work but only for the last 60 days. Pipeline backorders: latest `imported_at` cohort only.

**Navigation redesign (23 Oct 2026, commits 14ffa41…b51a4ad), from our + Codex's UI review:** profiles open on an AnswerStrip + NeedsAttention list (actionable only), with a sticky SectionRail (components/isf/layout.tsx: counts, amber/red dots, "/" search, deep links `?…&at=<section>`); reference sections fold into "More product details". Supplier page: exceptions + "Coming next" before the SKU table, which sorts by attention with quick filters. Receipt investigator: tabs POs / Side by side / Receipt ledger + sticky Investigation panel (no scroll jumps). Landing = queues from `/api/isf-search/overview` (backorders, arriving 7d, late POs, wrong-PO receipts via trace_receipt_variances). Colour rule enforced: amber = look here, red only for stale backorders / expired stock. Child-only or unknown families have no expected qty (noParent) — PO-8700706 showed 20,500% before.

**Substitution rule (Yasin, 26 Oct 2026):** a SKU received on a PO that doesn't order it is FIRST matched against the same PO — a line short in GXO's file by the same qty (±5%) = wrong product sent / received under wrong SKU (PO-04710: ordered 60 BB-TUD, got 60 BIO-T-60CAPS, both TUDCA). Only if nothing fits is it "meant for another PO". `substitutionFor` in lib/isf/profile/receipts.ts.

Related: [[project-inbound-portal]], [[ref_portal_shopify_app_scopes]], [[ref_healfops_receipt_data]], [[ref_gxo_receipt_email_skips]]


**Renamed 26 Oct 2026:** Yasin renamed the page to **Lookup** (nav label, page title, page registry). URL and page key stay `/isf-search` / `isf_search` so links and grants keep working. Superseded-PO rule: a line still to come is "Superseded" once ≥2 newer PO families (any supplier) have received the SKU; child POs (-C-n) are never "late".
