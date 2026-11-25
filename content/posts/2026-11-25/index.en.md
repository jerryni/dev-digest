---
title: "November 25 · Today's 10 Dev Picks"
date: 2026-11-25T07:00:00+09:00
draft: false
tags: ["digest", "2026-11", "ai", "security", "devtools"]
categories: ["daily"]
summary: "Agent operations, management-plane security, and locally testable infrastructure lead today's picks."
---

## Today at a glance

The interesting work today is around making agents operational rather than merely impressive. That means control planes, reusable procedures, formal guarantees, and a realistic view of subscription and identity dependencies. Security gets the other headline: management infrastructure deserves the same urgency as public application endpoints.

### 1. [Three LLM inflection points in twelve months](https://simonwillison.net/2026/Nov/24/llm-inflection-points/)
`Simon Willison · AI engineering`

Simon Willison maps recent LLM and coding-agent progress onto three capability inflection points. The useful framing is task-oriented: tool use and long-running work matter more than a one-shot demo. Evaluate agents against your actual delivery slices, not a generic leaderboard.

### 2. [CLI-Anything: making software agent-native](https://github.com/HKUDS/CLI-Anything)
`GitHub Trending · Developer tools`

CLI-Anything aims to expose software through interfaces that agents can drive. A GUI made for people is not automatically a reliable automation surface. Before adoption, check idempotency, authorization, and what happens after a partially failed command.

### 3. [Active intrusion campaign against Check Point management servers](https://www.greynoise.io/blog/check-point-security-management-servers-intrusion-campaign)
`Hacker News · Security`

GreyNoise reports active targeting of Check Point security management servers. Management planes often combine broad privilege with lighter day-to-day scrutiny. Inventory exposure, restrict administrative paths, and apply vendor guidance before treating this as a routine upgrade.

### 4. [A control plane for Claude Code](https://www.v2ex.com/t/1259417)
`V2EX · AI developer tools`

The V2EX discussion asks what a good control plane for Claude Code looks like. Once multiple agents run concurrently, the scarce resource is not terminal tabs but visibility into ownership, logs, and cancellation. A small auditable dashboard can beat another layer of prompting.

### 5. [Gemini AI Pro availability friction](https://www.v2ex.com/t/1259372)
`V2EX · Developer community`

Reports of trouble subscribing to Gemini AI Pro are a reminder that regional, payment, and identity constraints can break an engineering workflow. Teams standardizing on paid models should document fallback models, account ownership, and handoff procedures. Procurement availability is still availability.

### 6. [Formally verifying Rust OSS with Lean 4](https://zenn.dev/koukyosyumei/articles/31c8fcf4da45b7)
`Zenn · Formal methods`

This Zenn write-up describes using Lean 4 to verify a well-known Rust OSS project and uncover bugs. Formal methods are especially compelling where concurrency and invariants make tests incomplete by construction. Start with a compact core whose contract is clear and costly to regress.

### 7. [ExtendDB 1.0 brings DynamoDB compatibility to local machines](https://www.publickey1.jp/blog/26/awsdynamodbextenddb10.html)
`Publickey · Databases`

ExtendDB 1.0 provides a local, DynamoDB-compatible database across common desktop operating systems. That can accelerate local development and CI, but it is not proof that production limits, indexes, or consistency semantics match. Use it for fast feedback, then keep a production-like verification stage.

### 8. [Superpowers packages repeatable workflows for coding agents](https://github.com/obra/superpowers)
`GitHub Trending · Agent engineering`

Superpowers collects reusable capabilities and procedures for coding agents. The project is interesting because it turns test-first and verification steps into shared operational artifacts. Treat third-party skills like dependencies: inspect permissions and network behavior before granting them execution.

### 9. [jQuery 4.1 ships alongside jQuery 3.8](https://www.publickey1.jp/blog/26/jquery_41queryselectoralljquery_3xjquery_38.html)
`Publickey · Web platform`

jQuery 4.1 is now final, with 3.8 arriving as the last 3.x release. This is less a mandate to migrate immediately than a reason to inventory browser targets and plugin dependencies. Put real-page and analytics-path regression tests ahead of a version bump.

### 10. [Building a self-improving agent harness with Claude Code and Codex](https://zenn.dev/nttdata_tech/articles/9562962cc181a1)
`Zenn · Agent engineering`

This article explores a harness that coordinates Claude Code and Codex for iterative improvement. Self-improvement systems need unusually explicit inputs, acceptance criteria, and rollback points at every cycle. Running autonomously is not the same thing as being safe to deploy autonomously.

## Editor's note

Today's throughline is moving agents from chat windows into constrained engineering systems. Read the Check Point intrusion report first, then the Lean 4 case study for a longer-term correctness investment. Anthropic News was reachable, but had no verifiable technical announcement from the past 24 hours, so it was not forced into the selection.
