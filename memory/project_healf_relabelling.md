---
name: project-healf-relabelling
description: Relabelling-team dashboard being built as a module inside inbound-portal — replaces the existing Google-Sheets-based US→UK relabelling workflow.
metadata: 
  node_type: memory
  type: project
  originSessionId: 76421fb9-82c3-42b4-9051-2419969aa970
---

Healf has a relabelling team that takes US stock and relabels it to be UK-compliant. They currently run the whole production queue on a Google Sheet ("MASTERSHEET - Healf daily production queue") with 6 process stages: Goods In → Line assignment → Delabelling (D1–D7) → Printing & Plotting → Labelling (L1–L7, including overlabel L5/L6 and Atwell applicator L7) → QC. The sheet does real work — routing logic, applicator-compatibility checks, QR uniqueness validation, cross-station aggregation — not just data entry.

**Goal**: replace the sheet with a transactional dashboard that operators use at desktop PCs with USB barcode scanners, while managers see live throughput/bottlenecks. Personal login per operator (replaces the manual "Labelled by" / "Person" fields).

**Why**: scale (5–20 operators, 200–1,000 cases/day target), eliminate sheet fragility, audit who-did-what, integrate with live SKU + PO data.

**MAJOR SCOPE EXPANSION (planned 29 May 2026) — the label-prep / design side.** The original module (warehouse Phases 0–9, of which 0/1/2 shipped) is only half the project. The second half brings the *pre-warehouse* work into the dashboard: Pick → data collection → label content authoring → compliance → design (Filestage) → print test → Sr approval → FTP → print-ready. Driven by three more Google Sheets the user gave me: Warehouse-PickList.xlsx, Label Database.xlsx (23 sheets incl. Products 5,787×63 and Ingredients 54k), Production-Queue.xlsx — plus PIM Foundations.docx.

**Unifying frame = the PIM Work Order model.** Relabelling = assembling a TSKU (sellable/Shopify) from a PSKU (US product, lives in HealfOps) + LSKU (UK label) per a BoM version. Label-prep authors the LSKU; warehouse executes the work order. **Everything keyed on LSKU** (`L_<tsku>_<rev>`). PIM-aligned naming from day one (`tsku_code`, `lsku_code`, `region`, `bom_version` placeholder) but NO full PIM tables built — future PIM = add-FKs not restructure. `relab_cases.sku` IS the TSKU-equivalent (documented, not renamed).

**Dashboard becomes mode-based**: a top toggle flips between Inbound Portal mode and Relabelling mode (own sidebar `components/relabelling/RelabellingSidebar.tsx`, own Overview tile-grid at `/relabelling`). LP-0a (mode toggle + sidebar + Overview shell, pure UI) shipped 29 May 2026.

**LP roadmap** (parallel to warehouse Phases 0–9; tracks meet only at warehouse Phase 7 which writes L-SKU consumption + `relab_cases.applied_lsku_code`): LP-0a ✓ (mode shell) → LP-0b (RBAC + Sprint-Brands + Reference Data editor) → LP-1 (Shopify stop-work alerts) → LP-2 (label content + ingredient editor + compliance audit trigger) → LP-3 (picking + data collection + samples + photo migration) → LP-4 (gated design state machine + compliance rules-check + Filestage + auto handoff) → LP-5 (L-SKU inventory + reorder). Full detail in CONTEXT §17 "Label-prep expansion".

**Migration ledger discipline (adopted 29 May 2026)**: `CONTEXT.md §9` "Relabelling module ledger" is the canonical source of truth for which `relab_*` migration blocks are applied vs pending. Migrations are handed to Yasin to paste, so file-contains-block ≠ block-is-live. ALWAYS check §9 before building UI that hard-depends on a block; update §9 the moment a block is confirmed applied. As of 29 May 2026: block c (Phase 0) ✅, block f (Phase 1) ✅, block h (Phase 2) ⛔ pending. (This rule exists because LP-0a shipped an Overview that queried Phase 2 columns from an unapplied block — assumed-state bug.)

**Key LP decisions**: RBAC roles (`designer`, `compliance_reviewer`, `senior_approver`, `relab_admin`) are many-to-many in `relab_user_roles`, additive/orthogonal to portal admin/manager/ops. Design pipeline is a state machine (backward transitions allowed, reason mandatory) NOT a linear DAG. Empty `application_type` blocks bookings (already live). Compliance = automated rules-check (block/warn/info) + human gate, run on explicit submit. Out of scope: full PIM, label artwork rendering, two-way Sheets sync, PSKU. Pick-List is a catalogue snapshot not a backlog (filter to active on import). Yasin to: Slack Karim re Filestage API, name Compliance Reviewer + Senior Approver before LP-2.

**How to apply**: this lives inside [[project-inbound-portal]] — not a separate repo. Follow that repo's conventions strictly (single migration.sql, `relab_*` tables in `public`, CONTEXT.md updates, background-sync pattern from `healfops_pos`).

**Decisions locked in** (2026-05-26):
- Stack: extend inbound-portal (Next.js 14 + Supabase + Vercel, already wired)
- Schema: `relab_*` tables in `public` (no separate schema — matches repo style)
- Auth: personal login per operator, new `operator` role with RLS limiting them to relabelling routes
- Scanners: USB keyboard-wedge (typed input + Enter)
- Rollout: station-by-station, starting with Goods In (case)
- Integrations now: Shopify (already live in the parent app), HealfOps POs (already cached). Deferred: Google Drive print/cut files, GXO feed
- Source xlsx for master data import: `~/Downloads/MASTERSHEET - Healf daily production queue.xlsx` — `SKU MASTERLIST` (~700 SKUs, 25 cols) and `Applicator Settings` sheets are the seed

**Rollout phases** (sheet retired tab-by-tab):
0. Scaffold module routes + schema + master-data importer + Shopify reuse
1. Goods In (case) → retires `1. Goods In (case)`
2. Goods In (unit, 100 QRs/case) → retires `1. Goods In (unit)`
3. Line assignment (routing engine + applicator compatibility) → retires `1. Line assignment`, `(Batch orderer)`
4. Delabelling D1–D7 → retires `2. D1–D7`
5. Printing + Plotting → retires `3. Printing station`, `4. Plotting station`
6. Labelling L1–L7 → retires `5. L1–L7`, `Applicator Settings`
7. QC + end-of-shift reporting → retires `QC`, `Data Export – QCEnd of Shift`, `Raw`
8. Manager throughput/bottleneck/operator-stats dashboards → retires `Overall process view`

**Three pieces of real work** (not just CRUD) that must be first-class in code:
- Routing engine (line assignment + applicator compatibility + priority)
- Validation engine (QR uniqueness, pallecon existence, SKU-active check, batch/expiry location matches Masterlist)
- Aggregation engine (rollups across 7 D + 7 L stations into batch and pallet views)

The validation logic currently duplicated across sheet formulas should consolidate into one server-side `validate_case()` function called by every station screen.
