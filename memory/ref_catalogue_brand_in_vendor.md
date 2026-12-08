---
name: ref_catalogue_brand_in_vendor
description: Healf product titles are variant titles with NO brand in them; the brand is shopify_stock.vendor (populated 15,205/15,205) — any text match that ignores it scores the most discriminating word at zero
metadata:
  type: reference
---

`shopify_stock.display_name` is a VARIANT title and never contains the brand:

- `LMNT-VP` → "Recharge Electrolytes - Variety Pack - 12 sachets"  (vendor "LMNT")
- `BIOC-MBC-60` → "Methyl B Complex - 60 caps"  (vendor "Biocare")
- `H-HRLE-20` → "Raspberry Lemonade - 20 sachets"  (vendor "Humantra")

So any lexical match of customer text or a photo reading against `display_name`
scores the brand — the most discriminating word available — at **zero**, while generic
words ("electrolyte", "drink", "variety") carry the match to a different company's
product. Verified live: a correct photo reading of "LMNT ... Variety" matched a
TruHeight variety pack.

**Always load `vendor` and use it to narrow before scoring**, then drop the brand's own
words from the comparison (they cannot appear in a variant title). Inside one brand, one
further matching word is a real identification. Fixed 2026-10-22 in
`lib/complaints/mispickInvestigation.ts` (`detectBrand`/`brandIndex`).

Related gotchas in the same matcher: collapse singular/plural, and treat dosage-form
words (caps/capsules/sachets/tablets) as stop words — the quantity that would really
distinguish "60 caps" from "120 caps" is a bare number and those are already dropped,
so all they do is let a sibling win on spelling.

Related: [[project_gxo_mispick_weekly]], [[ref_sku_supplier_lookup]], [[ref_gorgias_ticket_photos]].
