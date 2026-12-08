---
name: ref-dwor-pdf-format
description: "DWOR has been PDF-only since 20 Oct 2026; the portal now ingests the PDF (Outbound + Returns) via lib/labour/dworPdf.ts; what the PDF holds and what's still pending"
metadata:
  node_type: memory
  type: reference
  originSessionId: e7d4fcfb-faab-4bee-8d76-c5dc1fcc5fe3
  modified: 2026-11-24T13:41:35.497Z
---

Since 20 Oct 2026 GXO's "DWOR" email (ben.idowu / chad.harp @gxo.com) carries only a ~6-page Power BI PDF ("HEALF DWOR BI PBIX …pdf"), no .xlsx. The xlsx-only ingest stopped.

**Now ingested (shipped 24 Nov 2026, commit dde3186):** `lib/labour/dworPdf.ts` parses the PDF and emits the SAME canonical metric slugs `dwor_labour_daily` already reads, so NO SQL change. `/api/dwor/upload` sniffs `%PDF-` and branches to `parseDworPdf`; everything downstream (upsert/prune/audit log) is unchanged. unpdf extracts the text; parsing is scoped per page + positional with shift-sum/shape guards that throw on a column shift rather than write wrong numbers. Handles both bare-day and the older "Monday, October 26, 2026" layout.

**Recovered from the PDF:**
- Outbound — full: core/agency AM+PM shifts, total_shifts_received (= sum of the 4 shift cols), total_hours_finance_view (= shifts × 8, emitted explicitly), total_hours_true_prod_view (= "Hours Used"), orders_actual (= Shipped Order), order_forecast (col 0 of the efficiency table).
- Returns — derived: actual_hours = Unit Returned ÷ Return UPH.
- GXO self-reported (section `sla`, keyed to latest reported day, added 24 Nov 2026): `forecast_accuracy` (from the SLA tables, anchored on "Achieved" — NOT GXO's separate gauge figure, NOT the Hours-Budgeted col), `overall_sla` (from "Overall SLA Yesterday"). Stored as percent numbers (124 = 124%). Surfaced on /pnl/this-week and the Pipeline ship-day panel next to OUR forecast accuracy (dispatched orders ÷ order_forecast via [[ref_outbound_analytics_sources]] shipment_lots_shipped_by_day). GXO's figure is usually wrong; ours is the one to trust. **These metrics + order_forecast only exist in files ingested after 24 Nov 2026 — re-run the backfill (idempotent) to populate history.**

**Still NOT in the PDF (left NULL, never 0; a warning is logged each file):** Inbound hours (chart labels only, no table, no core/agency split), Replen putaway/pull (chart only), Inventory Control (absent entirely). The `/pnl/this-week` tab now notes which departments are absent so a week-on-week £ fall isn't misread as "cheaper". To restore these, GXO must send them as tables (or a data file) — open ask.

**Caveats:** PDF column HEADERS drift almost weekly (Order Actual→Budgeted, Hours required→Hours Budgeted, OPH Actual/Adj→Prod/Budget) but column ORDER is stable — hence positional parsing. OPH column labels contradict the email's own text (header "OPH Budget" carries the "true prods" value, "OPH Prod" carries "adjusted") — unresolved question for GXO. "Hours Used" = worked/true-prod hours; finance hours = shifts × 8.

**Done 24 Nov 2026:** live n8n DAILY flow ("GXO DWOR → inbound portal (daily)") updated in the UI to accept pdf (Gmail search `filename:(xlsx OR pdf)` + "Pick the xlsx" regex `/\.(xlsx?|pdf)$/i`) and Published — today's PDF ingested end-to-end (POST Success). BACKFILL flow ("…HISTORICAL BACKFILL, run once") run with START='2026-10-20', TEST_RUN=false: all ~25 weekday PDFs 20 Oct → 24 Nov posted, no Error branch, so the 20 Oct → now gap is filled (Outbound + Returns only). Both n8n flows live in the `aiwellbeing` n8n account under Personal.

Related: [[project_pnl_module]]
