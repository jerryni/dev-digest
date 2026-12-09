---
title: "December 9 · Today's 10 Dev Picks"
date: 2026-12-09T07:00:00+09:00
draft: false
tags: ["digest", "2026-12", "ai", "developer-tools", "databases"]
categories: ["daily"]
summary: "The practical layer around AI agents takes focus: browser tooling, local transcription, testable specs, and database operations."
---

# December 9 · Today's 10 Dev Picks

## Today at a glance

The interesting AI work today is infrastructure, not leaderboard movement. Browser inspection, on-device speech-to-text, agent harnesses, and database proxies all address the awkward interface between impressive demos and accountable production systems.

## The picks

### 1. State of AI, 2026
*Source: Hacker News · [Read](https://openrouter.ai/state-of-ai/2026)*

OpenRouter's annual view looks at the AI ecosystem through availability, pricing, and usage patterns rather than a single benchmark. Treat it as market telemetry: model selection still needs latency, spend, fallback behavior, and workload-specific evaluation.

### 2. Earshot: speech-to-text that stays on your device
*Source: Simon Willison · [Read](https://simonwillison.net/2026/Dec/8/earshot/)*

Simon Willison covers an on-device transcription approach built around WebAssembly. For teams handling sensitive meetings or support calls, the useful questions are deployment footprint, offline behavior, and retention boundaries—not just transcription accuracy.

### 3. Chrome DevTools MCP on GitHub Trending
*Source: GitHub Trending · [Repository](https://github.com/ChromeDevTools/chrome-devtools-mcp)*

Chrome DevTools MCP gives coding agents a path to inspect a running browser: DOM, network activity, and performance instead of source-code guesswork. That makes it compelling, but it also calls for isolated test accounts, scrubbed data, and an audit trail before broad access.

### 4. Is using the CLI a liability?
*Source: V2EX · [Discussion](https://www.v2ex.com/t/1262948)*

This is a community discussion, not a benchmark or product review. Its useful premise is durable: the CLI's leverage is reproducibility and composition, especially when a workflow later needs to become a script, a CI job, or an agent tool.

### 5. Tracking price changes at LLM API relays
*Source: V2EX · [Discussion](https://www.v2ex.com/t/1263213)*

A community member is publishing relay API quotes, anomalies, and pricing changes; prospective users should independently verify the data. The broader lesson is sound: teams routing across model providers need their own dashboards for effective token price, failures, and billed usage.

### 6. Build your own coding-agent harness
*Source: Zenn · [Read](https://zenn.dev/finatext/articles/5f8e8dc8a4bc41)*

This popular Zenn post argues that an agent harness—context assembly, tool policy, and verification loop—is a product surface worth owning. A pragmatic start is to wire established tests and linters into the agent's definition of done before chasing prompt refinements.

### 7. Testing specifications as laws with TanStack Oracles
*Source: Zenn · [Read](https://zenn.dev/dress_code/articles/113cf87a4b76e6)*

The article explores property-oriented tests that protect a specification instead of enumerating only examples. It is especially relevant to stateful UI and data transformations, where a plausible happy path can hide broken edge behavior.

### 8. Nano Banana 3
*Source: Google Blog / Hacker News · [Read](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)*

Google's latest Nano Banana release drew substantial HN attention. Image quality matters, but production adoption turns on provenance, moderation, latency budgets, and a clear explanation of generated output to users.

### 9. Anthropic and OpenAI's joint cryptography statement
*Source: Anthropic News · [Read](https://www.anthropic.com/news/joint-statement-cryptography)*

The statement addresses recent cryptographic advances and preparation for post-quantum migration. Most application teams do not need an immediate algorithm swap; they do need an inventory of certificates, key lifecycles, and vendor dependencies.

### 10. Datadog open-sources PG Proxy
*Source: Publickey · [Read](https://www.publickey1.jp/blog/26/postgresqlpg_proxydatadog.html)*

Publickey reports that Datadog released PG Proxy, combining connection pooling, load balancing, and health checks for large PostgreSQL deployments. A proxy can simplify clients, but it also becomes a critical path—plan observability, failure drills, and rollback with the rollout.

## Editor's note

The two must-reads are Chrome DevTools MCP and the agent-harness article: together they show agents moving from code generation into controlled delivery loops. All requested sources were available today; the two V2EX items are clearly framed as community discussion, not verified news.
