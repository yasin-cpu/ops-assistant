---
name: external-review-verify-then-fix
description: "How the user wants static-review output (Codex etc.) handled — verify before fixing, tag unverified claims"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 2959b97a-d24f-4cee-9274-885bb7088a55
  modified: 2026-07-24T10:31:05.405Z
---

When an external/static reviewer (Codex, etc.) produces findings, the user's
standing discipline: **every finding is a hypothesis until verified against the
running surface.** Do not implement the list — verify each claim against the
actual form → API → DB path first, report which are TRUE vs which the reviewer
got wrong (state the false-positive rate explicitly, like the poKey pressure
test), then fix only the confirmed ones. For live data-entry surfaces, show the
diff before committing.

When turning a review into a backlog doc, include **only** curated items and tag
each `[VERIFIED]` / `[VERIFIED — FIXED]` / `[PARTIALLY-VERIFIED]` /
`[UNVERIFIED-CODEX-CLAIM]`, with evidence for verified ones and "what to check"
for unverified ones — so unverified hypotheses never harden into "facts" in the
ledger.

**Why:** matches the project's "shipped ≠ live: prove the running surface"
principle (see [[CLAUDE.md ops-artifacts rules]]). A polished static report reads
as authoritative but is untested.

**How to apply:** trace live code before any fix; quantify the reviewer's
accuracy; gate commits to sensitive surfaces on a shown diff; tag every backlog
item by evidence status. First applied 2026-07-24 to the Codex holistic review
(finding #1 `/raise` data loss, verified 0/3 false positives, fixed in `245f439`;
backlog `docs/codex-review-backlog.md`).
