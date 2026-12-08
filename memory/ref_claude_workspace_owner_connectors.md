---
name: ref-claude-workspace-owner-connectors
description: "Healf's Claude workspace is a Team/Enterprise plan — only workspace Owners can add a custom connector, which blocks ordinary staff from adding the portal MCP connector themselves"
metadata:
  node_type: memory
  type: reference
  originSessionId: 4aaa2b1b-600d-43c3-a15e-d8a7f7b878f8
  modified: 2026-11-18T15:21:15.031Z
---

Hanif hit "only owners can add" when trying to add the portal's MCP connector (18 Nov 2026). That is an **Anthropic workspace** permission, not a portal one: on Team plans only Owners / Primary Owners may add a custom connector, and on Enterprise also a custom role with "Manage access to Libraries". It has nothing to do with the person's `allowed_emails` role in the portal — Hanif is a portal `admin` and still could not add it.

Consequence: the connector has to be added **once, org-wide, by a Claude workspace Owner**. Members then click Connect under Settings → Connectors and each run their own OAuth sign-in, so each still gets only their own `user_page_permissions`. Adding it org-wide does not pool anyone's access.

Side effect to weigh before an Owner adds it: it becomes visible to everyone in the Healf Claude workspace, and any @healf.com address can sign in to the portal, so anyone could connect. Someone with no grants sees only the Cancellations dataset (open to all staff by design) — same as the portal.

Related: [[project-inbound-portal]], [[ref-portal-repo-org-sso]]
