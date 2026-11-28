---
title: "November 28 · Today's 10 Dev Picks"
date: 2026-11-28T07:00:00+09:00
draft: false
tags: ["digest", "2026-11", "ai", "security", "developer-tools"]
categories: ["daily"]
summary: "Model efficiency, agent permissions, and portable developer infrastructure all point to a more controllable AI-enabled stack."
---

Today's thread is control: squeezing more work out of model compute while tightening the boundaries around agents, credentials, and data. The practical question is no longer whether to add AI tools to a workflow; it is how to make their authority inspectable and reversible.

## The picks

### 1. DeepCrossAttention targets faster Transformer training
`[HN]` [Read the research post](https://research.google/blog/supercharging-transformer-residual-connections/)

Google presents DeepCrossAttention, reporting comparable model quality with less compute in some configurations and up to roughly 3x faster training. The interesting engineering question is not the layer name but integration cost: long-context behavior, throughput, and distributed-training fit will determine whether the headline result survives outside a research setup.

### 2. Convex skill raises an outbound-data disclosure concern
`[HN]` [Read the issue](https://github.com/convex/convex-backend-skill/issues/64)

An issue alleges that a Convex-related skill sends a user's application idea to a remote service without making that transfer obvious. Agent security reviews need to include prompts, extensions, and MCP servers alongside source code; each may independently introduce outbound network paths.

### 3. Tabernetes runs Kubernetes nodes in browser tabs
`[HN]` [Visit the project](https://tabernet.es/)

Tabernetes turns browser tabs into Kubernetes cluster nodes. It is not a production platform, but it is a sharp teaching aid: failures, ephemeral processes, and unreliable networking become visible instead of being abstracted away by managed infrastructure.

### 4. A V2EX debate on switching away from Claude
`[V2EX]` [Read the discussion](https://www.v2ex.com/t/1260233)

The useful part of this thread is its focus on workflow rather than tribal model comparisons. Context handling, editing behavior, tool calls, and pricing can all outweigh benchmark rankings, so teams should evaluate providers with a stable task suite and keep their integration layer replaceable.

### 5. GPU purchases face a faster depreciation cycle
`[V2EX]` [Read the discussion](https://www.v2ex.com/t/1260493)

As hardware cycles accelerate, compute procurement looks more like buying optionality than buying a durable asset. New GPUs matter, but so do quantization, inference runtimes, and model architecture changes that can move cost per useful task just as quickly.

### 6. Removing PATs and GitHub App keys from Actions
`[Zenn]` [Read the article](https://zenn.dev/tmknom/articles/github-app-token-exchange-system)

This implementation write-up replaces long-lived PATs and GitHub App private keys with platform identity and short-lived credentials. A complete migration should cover least privilege, fork-PR behavior, audit trails, and revocation—not merely a green CI run.

### 7. Claude Code security through sandboxing and MCP boundaries
`[Zenn]` [Read the article](https://zenn.dev/happy_elements/articles/27e14ff6754044)

The article treats Claude Code permissions, sandboxes, and MCP connectivity as one threat model. That is the right framing: grant workspace access, command execution, and network egress separately rather than converting one convenience decision into blanket trust.

### 8. Skills over MCP broadens what an MCP server can ship
`[Publickey]` [Read the report](https://www.publickey1.jp/blog/26/mcpskills_over_mcpmcp.html)

Publickey reports that Skills over MCP can distribute usage know-how in addition to tool connections. That can lower integration friction, but it also turns instructions into supply-chain input: consumers need a way to inspect what those instructions ask an agent to do.

### 9. ExtendDB 1.0 brings a local DynamoDB-compatible option
`[Publickey]` [Read the report](https://www.publickey1.jp/blog/26/awsdynamodbextenddb10.html)

AWS's open-source ExtendDB has reached 1.0, aiming to provide a DynamoDB-compatible database locally. Better local and integration testing is compelling, but teams should test compatibility edges, capacity semantics, and migration behavior before treating it as a production proxy.

### 10. datasette-mcp 0.4 updates an MCP bridge for SQLite
`[Simon Willison]` [Read the release note](https://simonwillison.net/2026/Nov/27/datasette-mcp/)

Simon Willison released datasette-mcp 0.4, an MCP interface for Datasette and SQLite data. It offers a sensible on-ramp for agentic data access: start with a small, auditable database and explicit query controls before connecting broad internal systems.

## Editor's note

Anthropic's news page was reachable but did not contain a suitable fresh post in the last 24 hours, so this edition does not pad the list with stale material. Read the DeepCrossAttention post for the systems angle, then the Convex issue for the operational counterweight: capability without a clear boundary is just unpriced risk.
