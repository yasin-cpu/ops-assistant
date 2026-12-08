---
name: project-aged-stock
description: "Finance aged-stock view at /stock/aged (built 15 Oct 2026) — dates GXO pallets from licence plates, corrected for re-plating; reads Snowflake live, no migration"
metadata:
  node_type: memory
  type: project
  originSessionId: f76e7d77-2ae0-49b9-81f4-3b4b134d9ef9
  modified: 2026-10-15T14:57:14.787Z
---

Built 15 Oct 2026 for finance: "how long has everything been in the warehouse at month end". `/stock/aged` + `/api/stock/aged?as_of=` (plate-level CSV with `&format=csv`). Details in inbound-portal CONTEXT.md "Aged Stock".

Key choices: position = one GXO stock-file run in Snowflake (floor 2026-07-06); each line dated by best evidence (confirmed receipt plate → re-plate inherits batch receipt → plate date → pick face via batch → SKU FIFO estimate). Plain plate dates over-state freshness because ~35% of batched plated units sit on re-plates ([[ref-gxo-lpn-encodes-receipt-date]]).

30 Sep 2026 result: resale good stock £10.67M at cost, 21% by value over 180 days, and `TUH-TUHWGTK` (£199.25 × 6,692) alone is £1.33M of that. Worth confirming that cost with finance before anyone quotes the over-180 figure.

Related: [[project-inbound-portal]], [[ref-gxo-stock-file-runid-resend]].
