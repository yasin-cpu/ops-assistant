---
name: project_ic_requests
description: /ic-requests — daily prioritised task list to GXO's Inventory Control desk; replaces ad-hoc email, 10:00 weekday send
metadata:
  type: project
---

Built 13 Nov 2026. `/ic-requests` in inbound-portal.

**Why.** Russell White (IC Manager, GXO, russell.white@gxo.com) emailed Hanif and Yasin on
12 Nov 2026: Healf were raising IC tasks ad hoc all day from five people (Yasin, Ibrahim,
Cem, Luke, Hanif) and the IC team actioned each as it landed, which wrecked their own
prioritisation. His ask: one daily list of tasks **and the priority**, into the IC inbox
with him copied, **by 10:00**. Urgent things still supersede the list.

**The IC desk is `PFS.ICSOUDC@gxo.com`** — a shared GXO inbox. People who answer it:
John Polsom-Jenkins (IC Team Leader), Sylwia Kepa (IC Assistant TL), Russell White
(IC Manager), Barbara Pitera (copack picks).

**Thirteen request types**, from 122 threads sent to that inbox 15 Aug – 12 Nov 2026:
copack_pick (~31), xref (~17), stock_pull (~16), stock_check (~12), mismatch (~12),
adjustment (~9), quarantine (~8), breakdown (~7), item_setup (~5), copack_cleanse (~4),
transfer (~4), expiry (~3), stock_count (~3). `lib/icRequests/types.ts` holds the spec per
type; its `required` fields are what IC had to email back and ask for when missing (e.g.
a stock pull without "who is collecting and when" cost a day).

**Priority is a rank, not a label** — the old log sheet's priority column read 'Very High'
on 87% of rows. The list is an order; moving one task up pushes another down, and the email
numbers 1..N. Carry-over from previous days goes at the TOP, above today's new work.

**The urgent override is hidden** (13 Nov 2026): five taps on the "Going to IC at 10:00"
heading arm a Send now column for 30s. No urgent checkbox on the raise form. `urgent` is
written by `/api/ic-requests/send-now` alone, so it records an override that happened
rather than a box someone ticked. See [[feedback_hidden_send_overrides]].

**Completion: the thread is the reference** (16 Nov 2026). IC reply in prose with no ref,
so `sent_thread_id` + `list_position` addresses a task (which email, which line). The Apps
Script uses `GmailApp.createDraft().send()` — MailApp returns nothing — to hand the thread
id back at send time. `POST /api/ic-requests/replies` (bearer, n8n-fed, idempotent on
message_id) classifies with `lib/icRequests/replyClassifier.ts`: per task first, blanket
only when the reply says it covers all of them (a bare "Done" never closes a multi-task
list). **It proposes, never disposes** — nothing sets `status`; the With IC tab shows IC's
words and a human confirms. Same shape as `gxo_stock_pull_requests` and the cancellation
reply feed.

The n8n side is `docs/n8n/ic-request-replies.json` (16 Nov 2026). **Its Gmail credential
must be the mailbox the IC mailer SENDS FROM** — decided 16 Nov 2026: `yasin@healf.com`
("Healf Logistics"), the same account the cancellation requests go out from, so the Apps
Script is deployed under it and the n8n workflow must poll it. — Gmail thread ids are per-account, so any
other mailbox makes every post a polite 200 saying "no open tasks on that thread": replies
ingested, nothing matched, forever, with no error anywhere. Watchdog feed `ic-reply-feed`
(view `ic_reply_feed_health`, patch 2026-11-16b) exists for exactly that fault — it counts
matched against ingested rather than watching a timestamp, because IC have no schedule and
a reply-freshness check would page about GXO being slow, not about our plumbing.

**Outbound half went live 16 Nov 2026.** All three patches applied (`ic_reply_feed_health`
returns ok=true); Apps Script deployed under `yasin@healf.com`; `IC_REQUEST_MAILER_URL` /
`IC_REQUEST_MAILER_TOKEN` set in Vercel. Proved by a real send to PFS.ICSOUDC that
afternoon — a test raised through the Send now override, so it went to the live recipients,
retracted on the thread and closed as Cancelled with `urgent` cleared (`sent_at` kept: the
email really did reach IC). The 09:00+10:00 UTC weekday cron sends the first genuine list
on 17 Nov. Sign-off is "Thank you", not "Thank you Team" (f59c561).

**Still outstanding: the reply half only.** `IC_REPLY_FEED_TOKEN` in Vercel, then import
`docs/n8n/ic-request-replies.json` and pick the Gmail + Header Auth credentials. The label
is done: `IC-Reply-Processed` = **`Label_5`**, already in the JSON. **A cancellation reply
workflow IS running in n8n** (label `Cancellation-Reply-Processed`, 27 threads in 21 days
to 16 Nov 2026) — duplicate it to build the IC one; its credentials are the ones needed.
Until the IC workflow exists, outcomes are confirmed by hand on the page, which is how the
Sheet worked anyway. Expect watchdog fault 1 to fire once about a week
after lists start going out, then stay quiet — transition-only alerting.

**`CRON_SECRET` in `.env.local` does not match production.** Anything pointed at the live
cron routes with it silently 401s; `.env.prod` defines none at all. Rotate it in Vercel
(`openssl rand -hex 32`) if the `?preview=1` / `?test=1` paths are ever needed — Vercel
sends that same value as the bearer on scheduled invocations, so platform and app rotate
together.

`/adjustments/pulls` is the downstream tally of what GXO actually pulled; this page is the
upstream ask. Related: [[project_stock_pull_tally]], [[ref_gxo_dispatch_cutoffs]],
[[project_healf_onsite_role]].
