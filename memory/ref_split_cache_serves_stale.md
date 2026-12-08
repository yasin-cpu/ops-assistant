---
name: ref-split-cache-serves-stale
description: /pipeline Splits reads must come from the snapshot; live classifier times out. Repo function defs can lag live signatures.
metadata:
  type: reference
---

Since 28 Oct 2026 (patch 2026-10-28i), `pipeline_split_causes_cached` serves the snapshot whenever it was built today or yesterday, even if a newer pipeline upload landed. The live fallback (`pipeline_split_causes`) takes ~13s for 30d and times out for 90/180, so before this change every upload 500'd the Splits tab until the next refresh. The refresh cron now runs every 5 min, so Splits is at most one cycle behind.

Gotcha found on the way: the repo's copy of a function can lag the live one (the live return type had 3 extra late_sku_* columns), so `create or replace` failed with 42P13. Before replacing a function, read its live return columns (call it with limit 1 via REST) rather than trusting the patch files.

Related: [[project-splits-cause-taxonomy]], [[ref-supabase-cli-access]]
