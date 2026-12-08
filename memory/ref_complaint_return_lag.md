---
name: ref_complaint_return_lag
description: Returns against complained orders take a median 11 days to appear; only 28% land within 7, so "no return row" at report time is not evidence the customer kept the goods
metadata:
  type: reference
---

Measured 2026-10-22 over 2,315 warehouse-attributable complained orders (Jan–Aug 2026),
joining `gorgias_complaints.created_at` to the earliest `returns.shipped_date` on the
same order:

- 5.8% of complained orders ever get a return at all
- lag p50 = **11 days**, p75 = 19, p90 = 33, p95 = 41, p99 = 92, max 111
- within 7d: **28.1%** of the returns that ever arrive · 14d: 63.7% · 28d: 85.9% · **45d: 95.6%**

**Why it matters:** the GXO weekly mispick report runs Monday for the week before, so every
row it costs is 1–8 days old — exactly where ~72% of the returns still haven't happened.
The old two-state rule read an empty returns result as "the customer kept it" and costed
the week accordingly, biasing loss upward. Replaced with three states in
`lib/complaints/gxoLoss.ts`: returned / kept / unknown, `RETURN_SETTLE_DAYS = 45`.

For a `missing` line it's worse than weak — nothing reached the customer, so there is
nothing to send back and the absence is guaranteed. Always `unknown`; and a return row on
such an order is about a different line, so it isn't recovery either.

Re-running a week at 45+ days converts most rows from midpoint estimates to evidence.
Method: join complaints to the earliest return on the same order, bucket the day lag (local probe, `scripts/_*` is gitignored). Related: [[project_gxo_mispick_weekly]],
[[ref_gxo_returns_are_processed_returns]].
