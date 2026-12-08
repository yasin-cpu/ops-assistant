---
name: ref_schema_drift_manifest
description: inbound-portal — the schema-drift manifest is built from migration.sql ALONE, so a patch not appended there is invisible to the drift check
metadata:
  type: reference
---

In `inbound-portal`, `scripts/gen-expected-schema.mjs` (runs as `prebuild`) parses
**`supabase/migration.sql` only** to build `lib/schema/expected-schema.json`. It never
reads `supabase/patches/`. `/api/cron/schema-check` and the admin SchemaDriftBanner diff
that manifest against PostgREST, so **a table created by a patch that was never appended
to `migration.sql` is invisible to the drift check** — if the patch was also never applied,
nothing catches it and the table is simply missing at runtime.

Audit on 22 Oct 2026: 41 patch files / 72 tables were in exactly that state, back to July.
Backfilled; manifest went 147 → 219 tables and the real PostgREST check runs clean in ~3.5s.
That audit is how we found `2026-10-13d_pgtap_invariants.sql` had never been applied —
`/api/cron/invariant-tests` had been 500-ing since 13 Oct with only a `degraded` watchdog row.

**How to apply:** after writing a patch, append its table/column DDL to the tail of
`migration.sql` and re-run `node scripts/gen-expected-schema.mjs`. Append **tables and
columns only**, not the patch's functions/views — `migration.sql` replays top-to-bottom,
so an older `create or replace function` re-appended at the tail would override the newer
definition already above it. Order new tables after anything they reference by FK.

Related: [[ref_supabase_cli_access]]

**Shared-tree hazard (13 Nov 2026):** several Claude Code sessions run against this one
working tree, and `migration.sql` is the file they collide on. A concurrent session wrote
its own whole copy of `migration.sql` and silently clobbered an append made minutes earlier
(`grep -c` for the new table went to 0). **Re-grep for your table in `migration.sql`
immediately before committing**, and stage the file surgically rather than as-is — build the
blob from `git show HEAD:supabase/migration.sql` plus your own block, `git hash-object -w`,
then `git update-index --cacheinfo 100644,<sha>,supabase/migration.sql`. That commits your
append without sweeping the other session's half-done DDL into your push.
