---
name: project-case-desk
description: "inbound-portal redesign direction (Oct 2026) — \"case desk\" for GXO↔Healf mismatches; Phase A visual system, Phase B case model; Yasin's answers to the Phase B questions"
metadata:
  node_type: memory
  type: project
  originSessionId: d9b60a1f-e9eb-4f25-9d28-ad059f3298ef
  modified: 2026-10-13T16:10:48.759Z
---

Direction confirmed 13 Oct 2026 (addendum to the redesign brief): Yasin's team is Healf's presence on site — holds GXO to account, spots mismatches, gathers evidence, chases, turns issues into Healf actions. Never build GXO floor-running features (waves, cut-offs, labour). Target = Codex case model; structure prototype https://claude.ai/artifact/8AW9bQr3KG4V16kbAhnmXH. **Look switched to v1 later on 13 Oct (commit fe06765), v1 prototype https://claude.ai/artifact/Myb8w8aVC69h2WpU4ATu8E — never reintroduce the v3 signage style** (no Big Shoulders, aisle numbers, barcode marks, diagonal hazard stripes, Style/Font trials). .interface-design/system.md is the source of truth.

Phase A (visual system, no schema): accent = ink; yellow --mark = look here/GXO owes us, blue --link = on Healf/info, red --stop = breached only, green --go = verified only; warm graphite palette, sage --go active-nav bar + focus ring, soft amber --mark; IBM Plex Sans/Mono, titles IBM Plex Sans Condensed 600; radii 5/6/10/14; appearance = Theme + Density only (cookies).

Phase B answers (Yasin, 13 Oct 2026):
- Issues are raised with GXO by **email** → GXO reference = the email thread (subject/link + date), no ticket number.
- Ownership/SLA **per case type** → propose an editable table (owner + due time per type).
- Grouping: **one case per PO** (all SKU/lot mismatches on a PO; COPACK ageing groups by PO too).
- **Cases sit alongside** Inbound Issues (/raise) and Supplier Issues; those link to cases as evidence, not replaced.
- Schema (cases, case_observations, case_activity, case_tasks, case_links) to be proposed as a migration for review — never applied unasked. First case types: COPACK ageing, PO receipt mismatches. Proposal written at supabase/proposals/2026-10-13_case_desk_schema.sql (commit ae6f71d), awaiting sign-off on owners/SLAs/receipt tolerance.

Related: [[feedback-keep-portal-page-names]], [[project-inbound-portal]].
