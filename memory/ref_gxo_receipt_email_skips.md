---
name: ref_gxo_receipt_email_skips
description: "GXO sometimes never sends the nightly \"PO Receipt Today w/ Lot Expiry Ref\" email; the Receipts gap is upstream, not n8n/portal"
metadata:
  node_type: memory
  type: reference
  originSessionId: 8d2a7183-0f0b-4332-b07e-6dadb7a6cabc
  modified: 2026-10-15T09:40:35.706Z
---

The receipts feed (trace_inbound, Receipts pill) is fed by GXO's nightly email "PO Receipt Today w/ Lot Expiry Ref" from svc_ibi_report@pfsweb.com at ~21:58 UTC, loaded by n8n at ~22:00 UTC into /api/trace/feed. Full gap audit 15 Oct 2026 (trace_inbound starts 2 Jan 2026): 7 working days have no receipt data and no email: 25, 28, 30 Sep and 2, 7, 8, 13 Oct (~103.7k units put away across them; 30 Sep alone 61k). The 5 bank holidays without data (3 and 6 Apr, 4 and 25 May, 31 Aug) had zero putaway, so they are genuinely empty. GXO simply did not send it on 7, 8 and 13 Oct (busy weekdays, ~8.6k/10.6k/10.3k units put away per the ledger IQ rows). Every email that did arrive was loaded. No trace_feed_upload_log row, not even a failed one, means no email arrived. Check Gmail before suspecting n8n. The fix is asking GXO to resend those days. Related: [[ref_pfsweb_report_emails]], [[ref_receipt_variances_gxo_vs_healfops]], [[ref_gxo_ledger_iq_transactions]].
