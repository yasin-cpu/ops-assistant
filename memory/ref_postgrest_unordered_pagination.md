---
name: ref-postgrest-unordered-pagination
description: Paginating a PostgREST/Supabase read with .range() and no .order() silently drops and duplicates rows — it under-counts rather than erroring.
metadata:
  type: reference
---

A `.range(from, from + PAGE - 1)` loop over a Supabase/PostgREST table **must** carry an `.order()` on a unique or tie-broken key. Without one, Postgres makes no promise that two separate queries return rows in the same order, so consecutive pages overlap and leave gaps. There is no error — the loop just returns a wrong, *plausible-looking* total, and it is almost always an **under**-count.

Found live in `lib/relabelling/inboundForecast.ts` on 29 Sep 2026: ~12,900 rows paged 1,000 at a time with no ORDER BY made the Inbound Forecast report 135,420 outstanding units against a true 172,636 — **21% missing**, for months, on a page the relabelling team resourced against. See [[project-relabelling-inbound-forecast]].

Fixes, best first:
1. Do the aggregation in **one SQL statement** (an RPC). Removes the failure mode instead of managing it, and is usually faster than the round trips.
2. If the loop must stay, `.order('<pk>', { ascending: true })` — and on a composite key, order by *every* column of it. A non-unique sort column has the same bug in miniature.

Belongs to the same family as the silent-failure rules in the repo's `CLAUDE.md`: a query that is wrong but does not throw is worse than one that does. Many other `.range()` loops in `app/api/**` have never been checked — see the audit task raised alongside the forecast rebuild.
