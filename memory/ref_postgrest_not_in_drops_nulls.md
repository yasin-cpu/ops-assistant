---
name: ref-postgrest-not-in-drops-nulls
description: "PostgREST/Supabase .not('col','in','(...)') silently excludes NULL rows — pair with an is.null branch inside .or()"
metadata: 
  node_type: memory
  type: reference
  originSessionId: 10ca08f7-3e2b-4f6a-b1d6-9c623c252216
  modified: 2026-10-07T14:07:32.690Z
---

SQL `NOT IN` is NULL for NULL columns, so supabase-js `.not('col', 'in', '(A,B)')` filters out every row where `col` is NULL — usually the opposite of intent when NULL means "still pending".

Fix pattern (multiple `.or()` calls AND together):

```ts
.or('completion_status.is.null,completion_status.not.in.(Cancelled,Complete)')
.or('check_in_status.is.null,check_in_status.not.in.(Complete,Flagged)')
```

Found 7 Oct 2026 in inbound-portal `/api/priority-pos`: bare NOT IN filters were silently excluding 203 null-confirmation and 3,768 null-check-in POs from the priority list. Same silent-exclusion family as [[ref-postgrest-unordered-pagination]]. Check other `.not(..., 'in', ...)` call sites when touching Supabase queries in this repo.
