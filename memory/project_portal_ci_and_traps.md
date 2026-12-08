---
name: project_portal_ci_and_traps
description: "Portal traps now live in the repo at .claude/skills/portal-traps/SKILL.md, and CI gates typecheck + lint + tests on push to main (16 Nov 2026)"
metadata:
  node_type: memory
  type: project
  originSessionId: 9f4aaf2b-823f-4ec3-8f5e-9bb8c94292d7
  modified: 2026-11-16T15:57:59.954Z
---

Two things changed in `inbound-portal` on 16 Nov 2026 (commits `96decba`, `e591e22`).

**The code-level traps are in the repo now**, not only in this memory directory:
`.claude/skills/portal-traps/SKILL.md` — 47 traps grouped as PostgREST/Supabase ·
Shopify · GXO feeds · Next.js build · UI state · feeds and staleness, each with
**Breaks / Spot (a grep) / Instead**, plus a review checklist. **When a new
code-level trap is learned, append it there as well as writing it here** — the
repo copy is what every session, reviewing agent and person actually gets.
Process rules (silent failures, ops scripts, LLM judges) stay in the repo's own
`CLAUDE.md`; the skill is the domain and API layer underneath it.

**CI exists**: `.github/workflows/ci.yml`, on push and PR to main, Node 24.
Three gating jobs — `npx tsc --noEmit`, `npm run lint`, `npm test`. All three
were clean when it was switched on (0 type errors, 0 lint errors, 803 tests).
32 `react-hooks/exhaustive-deps` warnings remain and do not fail the run.

**`next lint` had no config at all before this** — it just prompted
interactively and did nothing. `.eslintrc.json` (`next/core-web-vitals`) was
added, which would have made `next build` lint for the first time and fail
production on the backlog, so `next.config.js` carries
`eslint: { ignoreDuringBuilds: true }`: **linting is a CI gate, not a deploy
gate.**

Gotcha worth keeping: **`eslint-config-next` sets the TypeScript parser but never
registers the `@typescript-eslint` plugin**, so `@typescript-eslint/*` rules do
not exist under this config — an `eslint-disable` for one suppresses nothing and
raises "Definition for rule was not found" as an *error*. Six such directives
were removed rather than adding an undeclared plugin dependency.

CI reports *after* the push, so it does not stop a bad deploy reaching Vercel —
that needs the pre-push review gate (step 3 of Yasin's plan, not yet built).
Related: [[ref_next_page_exports]], [[pref_push_straight_to_main]],
[[project_inbound_portal]].
