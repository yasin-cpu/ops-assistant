---
name: ref-portal-mcp-vercel-firewall-ai-bots
description: "Portal MCP connector fails after sign-in because Vercel's firewall AI-bot rule denies Claude's calls to /api/mcp before they reach the route"
metadata:
  node_type: memory
  type: reference
  originSessionId: 25708a09-7054-473b-8fef-828d6d63970e
  modified: 2026-12-08T16:10:22.997Z
---

Found 7 Dec 2026 (Hanif's "signed in but then refused Claude's request" error). Every Claude connector since 20 Nov completed OAuth and got tokens, yet **no token has ever had last_used_at set**: the authenticated calls never reach the `/api/mcp` function (no `[mcp] POST ... auth=yes` log line). Vercel's edge firewall is denying them: a POST to /api/mcp with UA `ClaudeBot/1.0` returns 403 with `x-vercel-mitigated: deny`, while `python-httpx` / `Claude-User` get our own 401. The discovery probe and token exchange (python-httpx) pass, which is why sign-in looks fine.

Fix lives in the Vercel dashboard (Firewall → bypass custom rule for /api/mcp, /api/oauth/, /.well-known/, or set the AI Bots ruleset to Log). The Vercel MCP connector has no firewall permission (404 on firewall config); a team Owner has to make the change.

Diagnostic: after a sign-in, check `mcp_oauth_tokens.last_used_at` and the Vercel logs for `[mcp] POST ... auth=yes`. Tokens issued with no such line = edge block, not portal code.

**RESOLVED (checked 8 Dec 2026):** Hanif's connector issued 7 Dec 16:29 works — access token last_used_at 8 Dec 15:48. Earlier tokens (Camille's 20–30 Nov, Hanif's 16:14/16:15) never used; those users must reconnect. The portal MCP is usable as a live data source for agents.

Related: [[ref-claude-workspace-owner-connectors]], [[project-inbound-portal]]
