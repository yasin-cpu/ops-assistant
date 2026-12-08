---
name: ref-portal-analytics-posthog-not-loaded
description: inbound-portal has no PostHog — window.posthog is never initialised; usage events go to Vercel Web Analytics via lib/track.ts
metadata:
  node_type: memory
  type: reference
  originSessionId: d9b60a1f-e9eb-4f25-9d28-ad059f3298ef
  modified: 2026-10-13T14:29:24.038Z
---

PostHog was never loaded in inbound-portal (no init, no key in Vercel; lib/posthog.d.ts only declares the type), so every `window.posthog?.capture(...)` in the code is a silent no-op. Verified 13 Oct 2026.

Real analytics = Vercel Web Analytics (`<Analytics />` in app/layout). Page views readable via the Vercel MCP `aggregate_pageviews` (project prj_FtZpcxLkxtm1qmPPUNhTzGLnGsr9, team team_UtouApl805HnmIu779AE4yBr, group by `requestPath`). Nav-redesign custom events (nav_search_open/pick/abandon, nav_pin, home_task_click, home_recent_click, home_attention_click, section_tab_click) are sent through `trackNav()` in lib/track.ts — max 2 props, never search text.

Yasin chose Vercel over connecting PostHog. Related: [[feedback-keep-portal-page-names]], [[project-inbound-portal]].
