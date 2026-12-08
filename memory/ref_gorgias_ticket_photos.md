---
name: ref_gorgias_ticket_photos
description: Customer photos live in Snowflake FCT_GORGIAS__MESSAGES.ATTACHMENTS with unauthenticated public URLs; declared content_type is wrong ~1/3 of the time, so sniff the bytes
metadata:
  type: reference
---

`HEALF.HEALF_BI.FCT_GORGIAS__MESSAGES.ATTACHMENTS` (VARIANT) carries customer
attachments: `{content_type, name, public, size, url}`. Populated on ~9% of tickets
(12,778 of 136,317 since Jul 2026). Kinds seen: image/jpeg, image/png, video/mp4,
application/pdf.

**The URLs are unauthenticated** — a plain GET on `uploads.gorgias.io/...` returns 200
with no token. Never persist one on a report row or send one to a supplier: storing it
is publishing it. A mispick photo is a photo of a parcel, and the parcel carries a label
with a name and address.

**The declared `content_type` is wrong about a third of the time** (image/jpeg on PNG
bytes). The Anthropic API rejects the mismatch — this was 63 of 200 calls failing.
Sniff the magic bytes and treat the declared type as a hint only.

Measured value (200 tickets vs the human log's "SKU of Incorrect Item Shipped"):
reading the photo decided 30 / 19 correct (**63.3%**); the customer's typed words
decided 27 / 4 correct (14.8%). Four times better, still below the 91.7% order-matching
bar — so in `lib/complaints/photoIdentify.ts` a photo supplies candidates and is never
named to GXO. Misses are mostly *matcher* errors, not misreadings.

Ground truth: the sheet cell is `SKU (product name)`, not a bare SKU — split on `(`
before comparing, or exact matches score as misses.

Related: [[project_gxo_mispick_weekly]], [[ref_catalogue_brand_in_vendor]].
