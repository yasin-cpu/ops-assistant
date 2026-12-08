---
name: project-ops-assistant
description: Yasin's persistent ops assistant — private repo at ~/ClaudeProjects/assistant holds CLAUDE.md, journal.md and this memory dir (symlinked)
metadata:
  type: project
---

Set up 8 Dec 2026. `~/ClaudeProjects/assistant` is the assistant's home: `CLAUDE.md` (identity, sources, rules),
`journal.md` (open flags / decisions / closed — short-term memory), and `memory/` (this directory).

**Memory is now in that repo.** `~/.claude/projects/-Users-yasinrayes-ClaudeProjects/memory`,
`...-inbound-portal/memory` and `...-assistant/memory` are symlinks to `~/ClaudeProjects/assistant/memory`,
so local sessions and cloud routines share one brain. After writing memory, commit and push the assistant repo.
Pre-move backup: scratchpad tarball from that session (temporary); git history is the real backup.

**Why:** Yasin wants an always-on assistant that is up to speed, not a blank-slate ea-setup; cloud routines
can't read the Mac, so memory had to live in git. Private repo because memory names colleagues and suppliers.

**Still to build:** findings ledger in the portal (alert on open/worsen/overdue, not digest), cloud routines
(event wake-up via API trigger, daily 08:00 silent-if-quiet, weekly deep review + GitHub scout), Slack delivery.
Related: [[project-inbound-portal]], [[feedback-concise-replies]], [[ref-portal-mcp-vercel-firewall-ai-bots]]

**Ledger shipped 8 Dec 2026 (portal commit dbf5aca):** `/api/cron/assistant-ledger` every 30 min → `assistant_findings` (current), `assistant_finding_events` (history), `assistant_ledger_runs`. Sources v1: watchdog_incidents, invariant_test_runs failures, notifications open >7d per source (lib/assistant/collectors.ts — add collectors there). Sends only "overdue" Slack reminders (sources already alert on their own transitions) and wakes the routine via ASSISTANT_WAKE_URL / ASSISTANT_WAKE_TOKEN / ASSISTANT_WAKE_HEADERS env (critical opens/worsens, 6h per-finding cooldown, max 4/day). Patch 2026-12-08a needs applying.

**Two writers (8 Dec 2026):** the cloud routine `trig_01KwtJ6DUBqVp4zBGTYTmQL9` (daily 07:55/08:00 + API wake) pushes journal updates to main. Local sessions must `git pull --rebase` in ~/ClaudeProjects/assistant before writing memory/journal, and push after. First test run (cse_01QUaVvHvJDGMbz8pH5x7vxT) worked end to end: read ledger via Inbound_Portal connector, DM'd Yasin via Slack connector (self-DM → likely no phone buzz), pushed journal.

**Slack live (8 Dec 2026, portal b90d94f):** private channel `#yasin-assistant` C0CQ61LH8CF; Dashboard Reader bot (chat:write added by Yasin) posts ledger alerts there — first overdue reminder delivered 17:07. `/api/cron/assistant-inbox` every 2 min hands Yasin's messages to the routine (assistant_slack_inbox, patch 2026-12-08b applied); first Q&A worked 17:06. **Gap:** the routine's Default cloud environment egress proxy blocks portal.healf.com (403), so the signed reply link fails and answers fall back to the Slack connector (posts as Yasin, no buzz) — fix = allow portal.healf.com in the environment's network access. Portal MCP `lookup_sku` 400s with no `part` param (should default). Routine cron now 55 7 * * *.

**Self-reply loop, 8 Dec 2026 (fixed, portal 0be008a):** the routine's Slack-connector fallback posts AS Yasin, so the inbox read its answers as new questions. Guards now: ignore app_id/bot_id/bot_profile messages and any starting with 🤖 (routine prompt makes every connector post start with it), plus max 4 wake-ups per thread per hour. Reply links now use healf-inbound-portal.vercel.app (portal.healf.com unreachable from the cloud sandbox: proxy 502). Routine runs in Yasin's new environment env_01HXNbVb4APKEYJppBZX9xb7 with both domains allowed. **If you change the inbox or the prompt, keep the loop guards.**
