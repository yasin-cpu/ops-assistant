---
name: ref-healf-outbound-shape
description: Healf's outbound operating shape — peak multiples, order profile, SKU concentration, returns rate (52wk to 27 Sep 2026)
metadata:
  type: reference
---

Baseline numbers for any 3PL/capacity conversation, 52 weeks to 27 Sep 2026:

- **Volume**: 87,038 units / ~29,814 orders in an average week. Peak week w/c 24 Nov 2025
  (Black Friday) 129,317 units = **1.49×**. Only four weeks break +20%: Black Friday then
  three consecutive January weeks (+36/+28/+25%). 44 of 52 weeks sit within ±20%.
- **Peak day is the real constraint, not peak week**: Cyber Monday 1 Dec 2025 = 30,275
  units = **2.43×** an average day. Busiest observed dispatch day 8,695 orders = 2.04×.
  Both of the top two dispatch days are the day after a **bank holiday** — GXO does not
  pick on them, so the next day carries two days' orders. Otherwise dispatch runs 7 days
  a week; Tue heaviest (~5,175 orders/day), Sun lightest (~3,877).
- **Order profile** (13wk): 2.49 lines / 2.88 units per order, median 2/2. 21% single-line.
  **1.16 units per line** — piece-pick end to end, effectively no case picking.
- **SKU velocity** (13wk): 8,058 SKUs picked; **130 SKUs = 50% of picks**, 1,134 = 80%,
  246 SKUs (3% of range) = 58%. 1,540 SKUs picked <5 times = 0.38% of picks.
- **Returns**: 1.34% of units, 1.72% of orders, ~1,136 units/week. 86% resellable
  (R1/R3); the workload is inspect-and-restock, not disposal.

Built into `healf-outbound-profile.pdf` (generator in the session scratchpad:
data.py/daily.py/charts.py/build.py, Chrome headless → PDF). Sources and their windows:
[[ref-outbound-analytics-sources]].
