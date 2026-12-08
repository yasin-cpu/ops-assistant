---
name: project-stock-pull-tally
description: "/adjustments/pulls Stock Pulls tab — stock pulls Yasin emails GXO, extracted by n8n and matched to the ledger; match rule validated on 12 known pulls Oct 2026"
metadata:
  node_type: memory
  type: project
  originSessionId: 567c62ec-eb7d-4d46-a21e-039e1a72e267
  modified: 2026-10-15T16:45:22.057Z
---

Stock pulls are requested from GXO purely by email (yasin@ →
`PFS.ICSOUDC@gxo.com` / `pfs.inboundsoudc@gxo.com`, ~200 threads/year, subjects
almost always containing "Stock Pull"). `/adjustments` shows what GXO booked but
not what we asked for, so a requested pull was indistinguishable from stock that
moved on its own. Built Oct 2026: `gxo_stock_pull_requests` table,
`/api/stock-pulls/feed` (bearer `STOCK_PULL_FEED_TOKEN`), n8n workflow at
`docs/n8n/stock-pull-requests.json`, RPCs `match_stock_pull` +
`stock_pull_overview`, tab at `/adjustments/pulls`.

**Match rule, validated against 12 pulls read out of the mailbox — all 12 exact:**
- GXO books them under **791 Client Request** (11/12); the exception went to
  **781 Kitting/Rework** and was the email that said it was for a kitting
  request, so the code follows the stated purpose.
- Always **same-day** and at the **exact quantity asked**, booked **negative**.
  Window is −1/+3 days; 5 days swept in unrelated lot corrections.
- **791's overall net is strongly POSITIVE (+280,479)** — pulls are only its
  negative legs, so any tally of "791 net" is meaningless for this.
- **Net per DOCUMENT, never per leg.** LMNT-LS on 15 Oct is +134/−134 in one
  document (a lot re-key) plus a separate −134 in another; counting legs reports
  402 units against a request for 134.

**Two status columns that must stay separate:** `outcome` = what GXO *said*
("adjusted off", "done", "not in stock", "transferred", cancelled/reversed);
the ledger match = what actually *happened*. The gap between them is the point
of the page. A pull is NOT automatically an adjustment.

**Known holes, recorded not dropped:** partial-lot requests name stock by
location + LPN with **no SKU** ("BAZ21 0307 L26245587105 0430951 174") so cannot
match on SKU; some requests point at a Google Sheet or attachment the feed
can't open. Both land as rows with `extraction_status` partial/unresolved so the
tab shows them as gaps rather than implying no request was made.

Extraction uses **structured outputs** (`output_config.format`), not forced tool
use — `tool_choice: {type:"tool"}` is rejected on Claude 5 models.

n8n does NOT call Anthropic directly (26 Oct 2026): it POSTs `{transcript}` to `/api/stock-pulls/extract` (bearer `STOCK_PULL_FEED_TOKEN`), which uses the portal's `ANTHROPIC_API_KEY` and returns the raw Messages response. Yasin can't mint Anthropic keys; the key in his Notes is dead. Prompt/schema live in `lib/stockPulls/extractPrompt.ts`. Workflow imported to aiwellbeing.app.n8n.cloud; extract step verified 26 Oct.
Resolving the SKU-less lines against `wms_stock` via location+LPN is not built.
Related: [[ref-gxo-ledger-missing-fields]],
[[project-gxo-inventory-ledger-feed]].

**Scope (Yasin, 26 Oct 2026):** the page shows only Yasin's and Ibrahim's requests and only adjust-off purposes (eu, kitting, sampling, event, returns). Relabel/copack moves, quarantine/expiry sidelining and corrections are excluded: they never hit the adjustments ledger, so they read as false "not found". Ibrahim's/Roman's threads are still ingested and stored; the filter is in `stock_pull_overview`'s `scoped` CTE. Matching is per (thread, SKU) summed, not per pallet line.
