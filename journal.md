# Journal

Running record of what's open, flagged and decided. Newest first in each section.
Format: `YYYY-MM-DD — item — evidence — owner`.

## Open

- 2026-12-08 — Camille's portal MCP connections (20–30 Nov) never worked; all pre-date the firewall fix — `mcp_oauth_tokens.last_used_at` null on all her tokens — Camille to reconnect once
- 2026-12-08 — Findings ledger shipped (portal dbf5aca, cron every 30 min) but patch `supabase/patches/2026-12-08a_assistant_findings.sql` must be pasted into the Supabase SQL editor; until then the watchdog will flag 'Assistant findings ledger' stale — Yasin
- 2026-12-08 — Assistant build remaining: cloud routines (event wake-up via ASSISTANT_WAKE_URL/TOKEN, daily, weekly), Slack delivery to Yasin — Yasin/Claude

## Decisions

- 2026-12-08 — Build a persistent assistant on existing knowledge (CONTEXT.md, memory, followups, traps, git, portal MCP) rather than ea-setup's blank-slate interview — Yasin wants it up to speed from day one
- 2026-12-08 — Alerts fire on change (open / worsen / overdue), not as a daily digest; daily brief is silent when nothing changed — avoids alert fatigue (Codex's recommendation, agreed)
- 2026-12-08 — Private repo for assistant + memory — memory holds notes on colleagues and suppliers that shouldn't sit in the shared portal repo

## Closed

- 2026-12-08 — Portal MCP blocked by Vercel AI-bot firewall — fixed; Hanif's token from 7 Dec 16:29 last used 8 Dec 15:48
