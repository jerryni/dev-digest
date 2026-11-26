---
title: "November 26 · Today's 10 Dev Picks"
date: 2026-11-26T07:00:00+09:00
draft: false
tags: ["digest", "2026-11", "security", "ai", "developer-tools"]
categories: ["daily"]
summary: "Credential incidents, an old NFS flaw, and evolving MCP tooling make operational boundaries the theme of the day."
---

# November 26 · Today's 10 Dev Picks

## Today at a glance

The interesting thread today is not a shiny model release. It is the operational boundary around AI and infrastructure: credentials, legacy services, gateways, and tool protocols all need clear controls before they become somebody else's incident.

## 1. 1Password posts an update on its November security incident

**[Hacker News / EN]** [Read the update](https://1password.com/blog/update-on-nov-2026-security-incident)

Treat a credential-platform incident as a test of your own recovery playbook, not just a vendor news item. Teams using shared vaults, SSO, or browser extensions should know how to revoke sessions, rotate secrets, and inspect access trails quickly. Those controls matter most when the response window is short.

## 2. Nfs2root: a long-lived pre-auth remote root in Linux NFS

**[Hacker News / EN]** [Read the analysis](https://opensec.in/blog/nfs2root-cve-2026-99362)

NFS may be unfashionable, but it is still common in build farms, lab networks, and storage appliances. A pre-auth remote-root class of issue is a reminder to inventory internal exposures, not merely public endpoints. Patch level, network segmentation, and service ownership are all worth checking together.

## 3. Superpowers packages repeatable workflows for coding agents

**[GitHub Trending / EN]** [Explore the repository](https://github.com/obra/superpowers)

`obra/superpowers` is trending because it treats agent quality as a workflow problem, not solely a model-selection problem. Encoding discovery, testing, and review steps can make an agent less improvisational. The relevant adoption question is whether those workflows fit your CI and permission model.

## 4. Simon Willison maps three LLM inflection points in a year

**[Simon Willison / EN]** [Read the post](https://simonwillison.net/2026/Nov/24/llm-inflection-points/)

This is a useful corrective to snapshot benchmark thinking: context, tool use, and reliability compound. Engineering leaders can use that frame to decide which tasks can be delegated and where human acceptance still belongs. A model rollout without that boundary is just optimism with an API key.

## 5. Personal knowledge bases, minus the tool-shopping fantasy

**[V2EX / ZH]** [Join the discussion](https://www.v2ex.com/t/1259889)

The discussion returns to the hard bits: capture friction, retrieval, maintenance, and portability. Before attaching a RAG layer, decide what must stay local and whether you can migrate the underlying data. A tiny, durable intake habit beats an elaborate system nobody updates.

## 6. Is connecting DeepSeek to Claude Desktop useful?

**[V2EX / ZH]** [Join the discussion](https://www.v2ex.com/t/1259868)

Multi-model desktop workflows are convenient, but they also centralize sensitive context. For teams, the evaluation should include data classification, retention, authentication, and auditability—not only output quality. A unified UI should not turn into an unexamined data-exfiltration path.

## 7. Lean 4 verification of Rust OSS finds real bugs

**[Zenn / JA]** [Read the article](https://zenn.dev/koukyosyumei/articles/31c8fcf4da45b7)

Rust's type system does not automatically prove every state-machine property or protocol invariant. This account uses Lean 4 as a bug-finding tool, which is a more actionable posture than promising perfection. Start with small, high-consequence invariants in authorization or payments code.

## 8. Your AI gateway may be degrading model quality

**[Zenn / JA]** [Read the article](https://zenn.dev/google_cloud_jp/articles/7e29a9acf06557)

Retries, routing, truncation, and default parameters can all mutate a request before it reaches a model. When quality shifts, compare the original request with the gateway's actual decision and the resolved model version. Gateway observability is a quality-control feature, not merely a cost dashboard.

## 9. Skills over MCP brings usage guidance into the protocol

**[Publickey / JA]** [Read the article](https://www.publickey1.jp/blog/26/mcpskills_over_mcpmcp.html)

MCP is moving beyond connecting tools toward distributing instructions for using them correctly. That can reduce prompt duplication across clients, but it also makes skill definitions part of the supply chain. Review their content, versions, and permissions as carefully as you review a new integration.

## 10. Google Workspace MCP Server and CLI reach general availability

**[Publickey / JA]** [Read the article](https://www.publickey1.jp/blog/26/google_workspace_mcpgoogle_workspace_cli.html)

Making mail, docs, and calendars agent-accessible is useful precisely because those systems contain business context. Begin with narrow read scopes and preserve human approval for sending, sharing, and deleting. Read access and permission to export are separate decisions.

## Editor's note

Today's pattern is simple: capability needs a boundary. Start with the NFS analysis and Skills over MCP; they expose blind spots at opposite ends of the stack. Anthropic News was reachable but did not provide a verifiable technical announcement for today, so no weak official-blog item was added.
