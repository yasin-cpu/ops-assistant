---
name: project-owner-notifications
description: Owner notifications bell (scoped 23 Oct 2026) — routing agreed, Ibrahim on everything with clear-all; spec in docs/notifications-spec.md
metadata:
  type: project
---

Spec + file map: `inbound-portal/docs/notifications-spec.md`. v1 built 23 Oct 2026 (commit 135693a); **patch `supabase/patches/2026-10-23e_owner_notifications.sql` must be pasted into the SQL editor** before it works. Supplier-issues source is off because that sheet hasn't been imported since 24 May 2026. Oversight = `notifications_oversight` grant, not admin.

Routing Yasin agreed: inventory holds → Yasin; inbound issues + supplier issues → ops owner; short-dated stock → Ibrahim. Ibrahim and Yasin are notified on every item and both hold a clear-all grant (logged reason). Stock-adjustment flags are built but toggled off until refined. Every owner keeps a full history of issues routed to them.

**Why:** goal is getting issues actioned, not just alerting; Ibrahim resolves a lot directly.

**How to apply:** "actioned" = source closes or Ibrahim clears, never just read. Ibrahim = ibrahim.omar@healf.com; full current backlog shows at launch; Slack digest is v2. Open: launch backlog, Slack digest timing. Related: [[project-inbound-portal]], [[project-delisted-stock-actions]].

**26 Oct 2026:** Relabelling team (matt.irish@, roman@) gets two sources via team routing (`notification_teams`, `route_team`): lost revenue Bleeding now + Can't ship, and aged COPACK stock (page thresholds). Patch `2026-10-26a_notification_teams.sql` must be applied. Bell is "brief first + triage all" (Yasin's pick).
