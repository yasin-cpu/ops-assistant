---
name: ref-stock-pull-extractor-coverage-gaps
description: "gxo_stock_pull_requests / stock_pull_overview misses negative adjustments whose subject isn't pull-shaped, and any request that carries its detail in an attachment"
metadata:
  node_type: memory
  type: reference
  originSessionId: bd089c3a-6f0c-4c4e-ba00-52049ce38672
  modified: 2026-11-02T13:43:26.802Z
---

The n8n stock-pull extractor behind `gxo_stock_pull_requests` (feeding
`stock_pull_overview` and `/adjustments/pulls`) does NOT capture every negative
adjustment Yasin emails GXO. Confirmed by a Gmail audit of Oct 2026 (2 Nov 2026):

- **Non-"pull" subjects slip through.** Genuine negative adjustments sent with
  subjects like "Expired Units Removal" (CLO-MAL, 20 Oct), "Expired Stock in
  Location" (SYM-DE-MP, 5 Oct), "Stock adjustment" ("negatively adjust LMNT-3PKS
  to 0", 16 Oct) were absent from the table. These are expiry removals / zero-outs
  with no explicit SKU+qty pattern — the two things the extractor keys on.
- **Attachment-based requests are a known hole.** Aged-copack "cleanse" emails
  ("Aged Copack Returns" 1 Oct, "Aged Copack Mezz/Receipt" 2 Oct, "Copack
  Locations Cleanse" 14 Oct) carry the unit list as CSV attachments the feed
  can't open, so nothing lands. (Matches the partial/unresolved caveat in
  [[project-stock-pull-tally]].)
- **A false positive exists too:** a "Breakdown Req" (repack into singles, no
  stock removed) was counted as a pull. Breakdowns aren't negative adjustments.

So for a *complete* list of what Yasin requested to pull/adjust off, the portal
table is a floor, not the truth — cross-check `in:sent from:yasin@healf.com` to
`PFS.ICSOUDC@gxo.com` / `pfs.inboundsoudc@gxo.com`. Related:
[[project-stock-pull-tally]].
