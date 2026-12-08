---
name: project-inbound-portal
description: Healf logistics dashboard — Next.js + Supabase + Vercel at ~/ClaudeProjects/inbound-portal. The parent app being extended for relabelling.
metadata: 
  node_type: memory
  type: project
  originSessionId: 76421fb9-82c3-42b4-9051-2419969aa970
---

Healf's internal logistics dashboard. Mature codebase, in active use.

**Path**: `~/ClaudeProjects/inbound-portal`
**Stack**: Next.js 14 (App Router) + TypeScript + Tailwind + Supabase (SSR client) + Vercel
**Workload today**: mostly read-only analytics, plus some transactional writes (POs, deliveries, replenishment)
**Live integrations**: Shopify (SKU/variant/status), HealfOps PO API (cached via `healfops_pos` / `healfops_po_products` / `healfops_sync_runs` background-sync pattern), GXO file imports, n8n workflows
**Existing modules** (under `app/`): admin, auth, api, awaiting-putaway, copack-staleness, dashboard, dims, inbound-deliveries, inventory-holds, isf-search, mispicks, pipeline, pos, posm, priority-pos, purchase-orders, raise, reorder-velocity, replenishment, returns, stock, stock-anomalies, supplier-conformance, supplier-issues, xref-audit

**Conventions** (important — divergence shows up as bolted-on code):
- All tables live in `public`, prefixed by source (`healfops_*`, `pipeline_*`, `wms_stock`, `deliveries`). No non-public schemas.
- Migrations bundled in a single `supabase/migration.sql` file with dated section headers and decision rationale.
- Background sync = cache table + cron route + sync-runs log (template: `healfops_pos` trio).
- `CONTEXT.md` at repo root is the operational bible — 85KB, sections include Env vars, Auth model, DB tables, RPCs, Recent decisions with rationale, Pending work. Update it when changing anything material.

**Why this matters for [[project-healf-relabelling]]**: the relabelling module is being added inside this repo rather than as a fresh app, to reuse the existing Shopify mirror, HealfOps PO cache, auth, deployment, and operational tooling.
