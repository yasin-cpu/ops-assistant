---
name: feedback_hidden_send_overrides
description: inbound-portal — controls that email GXO immediately are HIDDEN behind a five-tap arm on a heading, never a visible checkbox
metadata:
  type: feedback
---

In `inbound-portal`, any control that sends mail to GXO **outside its scheduled digest**
is hidden, not merely discouraged. The pattern, now used twice:

- Five taps on a plain-looking heading arm it. Nothing on the page says so.
- Taps more than **1.2s** apart reset the run, so idle clicking never accumulates.
- It **disarms after 30s**, and after one send — one arming, one send.
- Armed, the page **says so**: a toast on arming, plus a visible re-label or a column
  that appears. A hidden control that mails a third party on an ordinary-looking click
  would be a trap.
- The count of overrides stays on screen next to the list.

Built: `/cancellations` (Yasin, 5 Nov 2026) — five taps on the log form's heading; the
save button becomes "Send to GXO now ⚡". `/ic-requests` (13 Nov 2026) — five taps on the
"Going to IC at 10:00" heading reveal a Send now column.

**Why:** the failure mode is a habit, not a mistake. A checkbox reading "supersedes the
list" beside every request is an invitation; within a fortnight everything supersedes the
list and the arrangement with GXO is back to ad-hoc interrupting all day — the thing the
daily digest was built to stop. A control you have to know about is pressed by people who
mean it.

**How to apply:** when adding an immediate-send path to any portal page, copy the arming
block from `app/cancellations/page.tsx` or `app/ic-requests/page.tsx` rather than adding a
visible toggle. Record the fact of the override on the row **at send time**, not when the
request is raised, so the count reflects overrides that actually happened.

Related: [[project_ic_requests]], [[feedback_portal_ui_consistency_not_redesign]].
