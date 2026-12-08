---
name: ref-appshell-remounts-on-nav
description: AppShell keys the page subtree on pathname, so NO React state survives navigation — area/layout-level caches must live at module scope
metadata:
  type: reference
---

`components/AppShell.tsx` renders the page subtree as
`<div key={pathname} className="page-in">{children}</div>` so each page fades
up on arrival. That key **destroys and recreates everything beneath it on every
navigation** — route layouts (`app/<area>/layout.tsx`) and any React context
provider inside them included.

**Consequence:** a layout-level provider CANNOT cache anything across
navigation in this portal. It is torn down and rebuilt on each click, and
refetches on mount.

**How to apply:** to share expensive data across the pages of an area, hold it
in a **module-level** variable in the hook (outside the keyed subtree), and
seed `useState` from it synchronously so the first paint shows data instead of
a skeleton. See `components/eu/useEuOps.ts` for the worked pattern (module
cache + TTL + in-flight dedupe + start-time stamping so a slow refresh cannot
overwrite a newer one).

**Don't "fix" this by removing the key** — the fade-up is a portal-wide
convention every page relies on; see [[feedback-keep-portal-page-names]] for
the general rule about not reshaping shared nav/chrome for one module.

Found 21 Oct 2026 building [[project-eu-ops-active-ants]]: a layout-level
provider *looked* like it worked (pages rendered fast because the SERVER cache
was warm), and only counting network requests exposed it — five tab clicks,
five fetches. **Measure the request count; do not infer caching from how fast
a page renders.**
