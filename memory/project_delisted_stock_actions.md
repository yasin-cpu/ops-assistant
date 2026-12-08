---
name: project-delisted-stock-actions
description: /stock/actions — cross-team clear-down list for delisted stock (5 agreed actions, owner, comments), replaces a proposed Google Sheet
metadata:
  type: project
---

Built 18 Sep 2026 in inbound-portal, from a Slack thread asking for a G-Sheet
tracker of delisted stock. Lives as the **Recommended Actions** tab on /stock
(`/stock/actions`), gated on the same `stock` page grant so merch, ops and
finance work one list.

- Population: every SKU whose Shopify lifecycle is archived / draft / unlisted /
  unknown that still holds units. A SKU under several products resolves to its
  **most-alive** state, so one live listing keeps it off the list.
- The five agreed actions (the thread's own numbering): list-disco, 3rd-party
  sale, return to vendor, promotions, dispose. Stored per SKU in
  `stock_action_plan` (sku PK, action/owner/comments/updated_by) — everything
  else on the row is derived live.
- Stock on hand is the whole position split five ways; see
  [[ref-stock-pockets-and-hold-overlap]] for why the holds and putaway files are
  not added on top.
- Owner is pre-suggested from `brand_owners` (brand owner, else ops owner).

At launch: 173 SKUs, 10,065 units, ~£63k cost / £105k RRP, 54 with no 90-day sales.
