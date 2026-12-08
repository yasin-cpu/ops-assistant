---
name: project-cancellation-requests
description: /cancellations asks GXO to cancel orders; dispatch requests were retired 18 Nov 2026 and must not be rebuilt
metadata:
  type: project
---

`/cancellations` logs CW cancellation asks and emails GXO a digest every two
hours, 06:00–20:00 London (Vercel cron fires 05:00–20:00 UTC so 06:00 London
survives BST). Each request is re-checked against the live pipeline at send
time, so a request that went past cancellable is written off rather than sent.

**Dispatch requests were retired on 18 Nov 2026 — do not rebuild them.** All
eleven ever logged: six resolved themselves before a send was due; the five
that were emailed had zero lines in GXO's file (all diagnosed `never_pushed`),
so GXO was being asked to dispatch orders they had never been given, and none
was answered. The failure is the push to GXO, not the picking, so it belongs
with [[project-wms-order-flow-flag]] and [[ref-pipeline-missing-unsent-lines]],
not in an email to the warehouse. POST returns 410; the cron is pinned to
`kind='cancellation'`. The `kind`/`stuck_cause` columns and the old rows stay
for the record.

GXO reply handling: n8n reads replies back onto each order. GXO sometimes
answers with **highlight colours instead of words** (green = cancelled, orange
= shipped, with a key at the top); the text extraction cannot see those, so all
orders in such a reply get flagged for review and need filling in by hand.
