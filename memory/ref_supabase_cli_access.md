---
name: ref-supabase-cli-access
description: "How Claude reaches the inbound-portal Supabase since the move to the company org (16 Oct 2026) — npx CLI, no brew, no connector"
metadata:
  node_type: memory
  type: reference
  originSessionId: c279c7d6-de54-4d6b-aadf-a2eaaeb8b5d5
  modified: 2026-10-21T12:25:56.639Z
---

Healf-Inbound (`xmgmljwnprxeekpdxbfg`) was transferred into the company Supabase org (`jamvtxsldeflmzhzmdkm`) — same URL and keys, so `.env*` and Vercel needed no change.

- The claude.ai Supabase MCP connector dropped out of sessions after the move; reconnect it via claude.ai → Settings → Connectors (company org) and start a new session.
- Fallback that works: Supabase CLI via `npx supabase …` (no Homebrew on this Mac). Logged in and `inbound-portal` linked on 16 Oct 2026; `supabase/.temp/` is gitignored.
- Remote has ~300 migrations applied via MCP with no local files, so never run `supabase db push` / `migration repair` — apply SQL deliberately.
- Plain REST reads/writes still work with `SUPABASE_SERVICE_KEY` from `.env.local`.
- Easiest scripted read: a node ESM script that builds a client from `.env.local` (`NEXT_PUBLIC_SUPABASE_URL` + `SUPABASE_SERVICE_KEY` — note it is `_SERVICE_KEY`, not `_SERVICE_ROLE_KEY`). ESM ignores `NODE_PATH`, so symlink the repo's `node_modules` into the scratchpad rather than writing temp scripts into the shared working tree.

**Vercel moved too.** The `healf-inbound-portal` project is now under team `team_UtouApl805HnmIu779AE4yBr` (Healf), not the old personal `team_LVuNxpBl04KZX45JTPNXTPnP` — Vercel MCP calls with the old team id return a bare "Project not found" 404 that reads like a permissions problem. `.vercel/repo.json` holds the current `orgId`; read it rather than reusing a team id from an earlier session.

Related: [[project-inbound-portal]]

**23 Oct 2026 update:** `npx supabase` failed here (new 2.122 packaging, no darwin-arm64 binary). `npm i supabase@2.54.11` in a scratch dir works, but that version has no `db query`, and `db push` is off limits, so SQL is applied by the user pasting it into the Supabase SQL editor. Reads work via REST + service key.

**SQL via CLI (9 Dec 2026):** CLI v3.5 has `npx supabase db query --remote [--read-only] "<sql>" | -f file.sql`,
run as Yasin's own login against the linked project (no DB password). `--read-only` uses
`supabase_read_only_user`; a write needs `--yes`, passed only after Yasin approves that patch. The claude.ai
Supabase connector can't be authorised because Yasin isn't Owner/Admin of the `healf` Supabase org, and it would
ask for "All projects". See CLAUDE.md for the patch rule.
