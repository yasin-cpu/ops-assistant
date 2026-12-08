---
name: pref-push-straight-to-main
description: "Yasin wants changes pushed straight to main, not via branch→PR"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 2cf8ab1b-603e-4696-bf08-d970d6c88685
  modified: 2026-09-08T13:23:57.759Z
---

Yasin prefers commits pushed **directly to `main`** (Vercel auto-deploys) rather than branch → PR, to avoid the manual merge click. Set 2026-09-08.

**Why:** solo internal tool (inbound-portal / "Healf Logistics Portal"); PRs just add a merge step with no reviewer.

**How to apply:** commit and push straight to `main`; **typecheck (`tsc --noEmit`) before every push** so a build break never reaches prod; if `origin/main` moved, `git pull --rebase` then push (never force-push). Still stage only the files you changed by explicit path — the working tree is shared across concurrent Claude sessions (see [[project_inbound_portal]]). Only fall back to a branch/PR for a genuinely risky change, and say why. Destructive DB ops still get a snapshot + explicit confirmation first.
