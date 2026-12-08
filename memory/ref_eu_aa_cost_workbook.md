---
name: ref-eu-aa-cost-workbook
description: AA Cost Variance workbook caveats — carrier rate-check only exists for Sept, business case assumes 100% Germany, inbound overbilled every month
metadata:
  type: reference
---

Harry's "AA Cost Variance Analysis" workbook (Google Sheet `1vyaQp-QP2eYpgiR0w6kWMpxF7aV6BPD8eC7K7ERv8wY`, owner harry.t@healf.com) is imported into `eu_aa_invoice_lines` + `eu_aa_cost_lines` by `scripts/eu-import-aa-costs.ts`. Three things about the data that the numbers do not reveal on their own:

**1. `billed_above_contract` is NOT comparable across months.** Harry rate-checked carrier lines for **September only** (67 lines, €245.72). May–Aug carrier lines have no rate check at all, so their carrier overbilling is *unknown, not zero*. Summing the column across all months (€2,788.76) mixes a checked month with four unchecked ones. Inbound is checked in every month: €2,543.04 total, of which **June alone is €1,946.94** — over half that month's entire €3,783 invoice.

**2. The business case assumes 100% Germany.** "Sept Data" tab: business-case country split is Germany 100%, Other 0%. September actual was DE 48.9% across 19 countries. On Harry's own bridge ("Sept Cost Variance Ops") **country mix is 89.2% of the shipping cost gap** — €1.49 of the €1.67 per-parcel gap. So the cost-per-order overrun is mostly a business case priced for a German-only operation, not AA overcharging. Restating the business case is a finance decision, not a dashboard fix.

**3. Figures are as INVOICED** — refunds AA is expected to make are not deducted, so the dashboard matches the invoice in hand (Harry's call).

Headline row label is `Per order excluding one-off setup fees (€)` — *with* the unit suffix. Match with `isHeadline()`, never `===`. Money columns are read by POSITION (D–I), verified 22 Oct 2026.

Per-order trend: May €40.70 (14 orders) · June €40.68 (93) · July €9.70 (400) · Aug €8.08 (984) · Sept €9.01 (1,699), against a €6.76 business case. Sept rose from Aug.

Related: [[project-eu-ops-active-ants]]
