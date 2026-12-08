---
name: ref_watch_the_source_not_the_worker
description: A cron returning 200 having fetched nothing looks identical to a quiet day — watch the data's own watermark (sync cursor), not last_completed_at
metadata:
  type: reference
---

The Gorgias feed died 2026-10-12 10:44 and nothing noticed for **11 days**, despite both
complaint syncs being registered with the cron watchdog. They were green throughout:

```
complaints_sync_state.last_completed_at   2026-10-23 07:30   green
complaints_sync_state.last_error          null
complaints_sync_state.last_run_tickets    0            <-- the tell
complaints_sync_state.updated_cursor      2026-10-12   <-- frozen
```

**A successful fetch of nothing is indistinguishable from a quiet day** unless something
watches the data. This is the fourth member of the silent-failure family in CLAUDE.md
(reconcileFlags, killed runs, swallowed query errors, now green-cron-stale-data), and the
lesson was already written into the `stock-snapshots` watchdog entry before we failed to
apply it to the busiest feed we have.

**Rule:** for any pulled feed, register a watchdog check on the **sync cursor** (the
high-water mark recorded FROM upstream), not on `last_run_at` / `last_completed_at`.
The cursor is upstream's clock, it is a single-row read (~110ms vs ~3s to order
`gorgias_contacts` by `created_at`), and frozen-cursor + green-cron localises the fault to
the source — a different team's problem from a dead job. Word the alert accordingly
(`freshnessNoun`), or the first hour goes on the wrong system.

Register lives in `lib/watchdog/feeds.ts` (split out from `cronWatchdog.ts` so node --test
can import it). Related: [[project_gxo_mispick_weekly]].
