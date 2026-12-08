---
name: ref-portal-repo-org-sso
description: Portal repo moved to how2go org on 5 Nov 2026; pushes need an SSO-authorised SSH key
metadata:
  node_type: memory
  type: reference
---

The Inbound Portal repo moved from `yasin-cpu/healf-inbound-portal` to `how2go/healf-inbound-portal` on 5 Nov 2026 (how2go is the GitHub login; "Healf" is its display name). The local remote in `~/ClaudeProjects/inbound-portal` now points at the org repo, and the other three folders (`-forecast`, `-isf`, `-relabelling`) are worktrees sharing that one `.git`, so one `remote set-url` covers all four.

how2go enforces SAML SSO. An SSH key that authenticates fine as `yasin-cpu` will still fail with "Could not read from remote repository" until it is authorised for the org at github.com/settings/keys → Configure SSO. That is the first thing to check if a push or fetch suddenly fails.

Vercel followed the transfer on its own — the project (team `healf`, project `healf-inbound-portal`) kept its Git connection, env vars, domains and all vercel.json crons. No reconnect was needed. Crons are Vercel-side and are unaffected by repo ownership either way.

Not yet reviewed: what how2go's base org permission grants Healf members on the repo. Related: [[project_inbound_portal]].
