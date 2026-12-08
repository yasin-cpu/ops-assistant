---
name: project_batch_integrity_alerts
description: "/trace Batch integrity tab — missing-batch and mis-keyed-batch detection; qualify on a RATE not a count, or 82% of findings are noise"
metadata:
  type: project
---

Built 2026-10-16 (patch `2026-10-16e`): `batch_integrity_flags` + `batch_integrity_scan(p_days, p_history_days)`, cron `/api/cron/batch-integrity-watch` (06:40 daily), surfaced on the **/trace "Batch integrity"** tab.

**The lesson worth keeping: blankness is not a fault, and a COUNT qualifier is not enough.**
- Base rates: 16.4% of inbound lines and 31.8% of shipped lines are legitimately blank (a third of what ships is not lot-tracked).
- First cut qualified on ">= 3 prior batched movements" and raised **589 outbound SKUs / 52,009 units**. Bucketed by how often the SKU *normally* ships with a lot: **481 SKUs (82%, 94% of units) were under 5%** — they cleared a count threshold out of thousands of lines while never normally carrying a lot. The real signal was **28 SKUs at 100%** that had just stopped.
- Fixed by qualifying on `pct_batched` over 180 days: ≥0.5 `high`, 0.2–0.5 `review`. Outbound 589 → 35 high + 19 review.

**Suspect codes judge against a longer window than they alert on.** 30 days found 90; with a 180-day comparison corpus (emitting only batches first seen in the last 30) it found 128. A mis-key is only visible against the SKU's other batches.

Tiers, because not every near-duplicate is an error: confusable char (B↔8, I↔1, O↔0), dropped prefix and one inserted char cannot both be real → `high`. A single substituted digit can → `review`, never auto-action. Real finds: `AG1-TP` held `B22273` and `822273`; `ANCNU-MCC-90` held `BI09224`, `BIO9224`, `BIO09224`, `09224`.

Backlog sizing: 30-day scan = 336 findings (triageable, what was seeded); 180-day = 3,565 (evidence pack for GXO, not a queue). Error rate: [[ref_gxo_batch_code_error_rate]].
