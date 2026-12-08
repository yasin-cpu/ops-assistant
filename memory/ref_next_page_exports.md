---
name: ref-next-page-exports
description: Next.js app/ page.tsx may only export the page (and Next config fields); tsc --noEmit passes but the Vercel build fails
metadata:
  type: reference
---
In inbound-portal, an extra `export const helper = …` in an `app/**/page.tsx` passes `tsc --noEmit` but fails `next build` ("is not a valid Page export field"), which breaks the production deploy. Keep helpers unexported in the page, or move them to a component/lib file.

**Why:** 26 Oct 2026, the HALO Stage Times page exported `fmtDur` → production build failed (commit 24a966f), fixed in d78894c.
**How to apply:** before pushing a new page, grep it for `^export` — only `export default` (and route config like `dynamic`) is allowed. Related: [[pref-push-straight-to-main]].
