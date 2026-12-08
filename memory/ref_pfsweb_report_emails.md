---
name: ref-pfsweb-report-emails
description: "GXO/PFSweb pushes every warehouse report hourly to yasin@healf.com from svc_ibi_report@pfsweb.com — this is the upstream source for most inbound-portal feeds, and the Gmail connector can find them but cannot download their attachments"
metadata: 
  node_type: memory
  type: reference
  originSessionId: 74406a2a-7241-4c80-a1a5-59c15c3cbd4c
  modified: 2026-09-10T13:05:19.851Z
---

Every GXO warehouse report reaches Healf as an **hourly email from
`svc_ibi_report@pfsweb.com`** (display name "PFSweb Web Focus") to
**`yasin@healf.com`**, body always "Please see attachment(s).", one `.xlsx`
attached. This is the upstream source for most of the inbound-portal feeds.

Report subjects seen (each its own hourly/daily schedule):

| Subject | Feeds |
| --- | --- |
| `Healf Stock File w Lot and Expiry` | the LOT↔BATCH bridge — see [[ref-gxo-lot-batch-namespaces]] |
| `PO Receipt Today w Lot Expiry Ref` | `trace_inbound` |
| `Sales History with Lot Reference` | outbound by lot — **not yet ingested, worth a look** |
| `Item xRef Report` | xref |
| `Healf Returns Yesterday by Line` | returns |
| `HealfEU Shortsellreport` / `HealfEU ExpirationDatereport` | not ingested |

n8n consumes these and stamps `*-Processed` labels on his mailbox
(`WMS-Stock-Processed`, `Pipeline-Processed`, `Putaway-Processed`,
`Returns-Processed`, `xRef-Processed`, `OpenPOs-Processed`,
`InventoryHolds-Processed`). A `Stock File` label and a `Reports` label also
exist, which make exact Gmail queries easy.

**Gmail connector caveats — both cost real time on 10 Sep 2026:**

1. **Check which mailbox is connected before concluding anything is absent.**
   The connector was authenticated as **`orders@healf.com`**, not `yasin@`, so
   six searches for the stock file came back empty and I read that as "these
   emails don't exist". `orders@` is cc'd on huge amounts of supplier/PO traffic,
   which made the wrong mailbox look like the right one. The definitive test is
   `in:sent` — the `sender` on a SENT-labelled message IS the authenticated
   address. Label sets are the other tell: compare `list_labels` against what
   the user sees in their sidebar. `yasin@` was added 10 Sep; both may now be
   available.
2. **The connector returns attachment metadata but never the bytes** —
   `attachments[]` gives `filename`, `mimeType` and an `id`, and there is no
   download/get-attachment tool. So it can find, date and enumerate files but
   cannot extract them. To actually parse one it must reach Google Drive (the
   Drive connector's `download_file_content` works — oversized results are
   saved to a local tool-results file, then decode the base64 with Bash) or a
   local folder.
3. Quoted phrases in queries are unreliable — `"Healf Stock File"` returned
   nothing while the unquoted keywords worked. The tool docs warn about this;
   prefer unquoted keywords, `from:`, and `filename:`. `before:`/`after:` do
   work correctly.
