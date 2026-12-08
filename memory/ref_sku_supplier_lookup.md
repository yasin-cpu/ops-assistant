---
name: ref-sku-supplier-lookup
description: How to resolve SKU -> supplier in Healf-Inbound, and the "New Brand" placeholder trap in dim_suppliers
metadata:
  type: reference
---

To map a SKU to its supplier in the Healf-Inbound Supabase project (`xmgmljwnprxeekpdxbfg`):

`dim_skus` -> `dim_suppliers`, preferring `coalesce(supplier_override, computed_primary_supplier_id, supplier_id)`, then joining `dim_suppliers.supplier_name`.

Two caveats found 17 Sep 2026 while enriching a GXO bad-stock list:

1. **Not every SKU has a dim_skus row.** Newer/one-off SKUs (e.g. AFINA-SMB, AQT-CCWP) return null. Fall back to `shopify_stock.vendor`, which is populated for these.
2. **`dim_suppliers.supplier_name` can hold junk/placeholder values that are not real suppliers.** Confirmed cases:
   - `New Brand` — supplier_id `e483b89d-5460-4be3-8b9d-f7348397db0f`, on the BodyGuardz `BGZ-*` SKUs. Real vendor is BodyGuardz.
   - `GXO Extra Units UK` — attached to `OSPLW-OE-FS` (Ostrichpillow Orbit Earplugs). This is a GXO adjustment pseudo-supplier, not a real one; its sibling SKU `OSPLW-OE-MG` correctly says Ostrichpillow.
   Not every odd-looking name is wrong: `Adapter` on `USTOUK-PADPTR` agrees across dim AND shopify, so it is the genuine recorded vendor.

Practical rule: resolve via dim_skus/dim_suppliers, then override with `shopify_stock.vendor` whenever the result is null or a known placeholder. A good smoke test is to check sibling SKUs of the same product family — a lone odd supplier among consistent siblings is the tell.

Related: [[project-inbound-portal]], [[ref-shopify-product-status-sources]]
