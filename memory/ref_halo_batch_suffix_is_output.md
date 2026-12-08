---
name: ref-halo-batch-suffix-is-output
description: A trailing letter on a halo_completed batch_number marks the RELABELLED OUTPUT, not a mis-key — never match it by stripping the letter
metadata:
  node_type: memory
  type: reference
---

`halo_completed.batch_number` sometimes carries a trailing letter that GXO's
`wms_stock.batch` does not (`5315226011A` vs `5315226011`). 9% of HALO rows
(194 / 2,166 as at 27 Oct 2026) end in a letter. It is tempting to read this as
a keying variance and match on the stripped code. **Do not** — the suffix marks
the relabelled OUTPUT.

Proof is the plate date (see [[ref-gxo-lpn-encodes-receipt-date]]): in every case
checked, the suffixed plates are newer than the bare plates and line up with the
HALO completion dates, because relabelled stock is re-plated at the end of the
work. ANCNU-MCPP-24: bare `5315226011` plates = LPN day 231 (19 Aug receipt);
`5315226011A` plates = days 279/293/295 (6/20/22 Oct) against HALO completions on
7, 20 and 24 Oct.

So bare-code stock that HALO only shows under `…A` is genuinely unrelabelled.
Stripping the suffix to force a match would have falsely cleared 708 units
(ANCNU-MCPP-24 702u, MR-KVC-ORG 6u) of real pull candidates.

Only 5 SKUs estate-wide showed the bare/suffixed split, and 3 of those were not
even flagged — already proven, in COPACK returns, or pick-face. The matching in
`lib/relabelling/stockPull.ts` is correct as it stands; no change needed.

Same discipline as [[ref-batch-miskey-same-delivery-test]]: judge by delivery, not
code shape. Related: [[ref-gxo-batch-code-error-rate]], [[ref-gxo-lot-batch-namespaces]].
