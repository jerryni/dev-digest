---
title: "November 30 · Today's 10 Dev Picks"
date: 2026-11-30T07:00:00+09:00
draft: false
tags: ["digest", "2026-11", "ai", "infrastructure", "security"]
categories: ["daily"]
summary: "Failover drills, post-quantum adoption, and agent permissions all point to systems that remain testable and replaceable."
---

# November 30 · Today's 10 Dev Picks

## Today at a glance

Today's strongest thread is operational resilience. The interesting question is not which tool can act autonomously, but whether its access, handoffs, and recovery paths remain observable when something breaks.

## 1. Use failover often if you want it to work

**[Hacker News / EN]** [Read the post](https://bencane.com/posts/2026-11-25-failover-often/)

Failover is least trustworthy when it is a ceremony performed only during an incident. This is a useful push toward routine exercises that include observability, degraded dependencies, access controls, and the path back—not just switching traffic.

## 2. Tracking post-quantum encryption adoption

**[Hacker News / EN]** [Explore Cloudflare Radar](https://radar.cloudflare.com/post-quantum)

Post-quantum migration is becoming an operational concern, not merely a cryptography roadmap. Most teams do not need to implement algorithms, but they should inventory TLS termination, long-lived data, and devices that cannot be upgraded easily.

## 3. CLI-Anything packages GUI software for agents

**[GitHub Trending / EN]** [View the repository](https://github.com/HKUDS/CLI-Anything)

CLI-Anything aims to expose desktop applications through agent-friendly command-line interfaces. Coverage is the headline, but the engineering test is more mundane: previews, dry runs, reversible writes, and precise failure modes.

## 4. sqlite-utils 4.2.2

**[Simon Willison / EN]** [Read the release](https://simonwillison.net/2026/Nov/29/sqlite-utils/)

Simon Willison released sqlite-utils 4.2.2. SQLite tooling often disappears into prototypes and local data pipelines, which makes routine dependency upgrades and reproducible tests more valuable than its apparent size suggests.

## 5. Multi-agent coding needs a handoff contract

**[V2EX / ZH]** [Read the discussion](https://www.v2ex.com/t/1260689)

A developer asks how to get agy and Codex CLI to work through one problem without repeated copy-paste. The scalable answer is not agent-to-agent chatter: define task boundaries, compact context, artifact formats, and the human acceptance step first.

## 6. Local automation needs recovery semantics

**[V2EX / ZH]** [Read the discussion](https://www.v2ex.com/t/1260668)

A thread on Remote Buddy's growing capabilities is a reminder that desktop automation is stateful in ways cloud APIs are not. Focus, foreground windows, and device state matter; consequential operations need confirmation and a recoverable path.

## 7. MCP moves to a twice-yearly update cadence

**[Publickey / JA]** [Read the report](https://www.publickey1.jp/blog/26/mcp39.html)

Publickey reports that MCP specifications will be updated on a regular March and September cadence. Predictable releases let both client and server teams schedule compatibility tests, deprecation messaging, and SDK upgrades instead of treating each change as a surprise.

## 8. Ladybird reaches alpha

**[Publickey / JA]** [Read the report](https://www.publickey1.jp/blog/26/javascriptwebladybirdmaclinux.html)

The independent browser project Ladybird, which is building its own rendering and JavaScript engines, has reached alpha and is available on Mac and Linux. It is early, but independent implementations are healthy pressure for web interoperability and monoculture risk.

## 9. Restricting CloudFront with fixed IPs or certificates

**[Zenn / JA]** [Read the article](https://zenn.dev/aws_japan/articles/cloudfront-mtls-ip-or-cert)

This comparison of fixed-IP allowlists and client certificates for CloudFront access gets the tradeoff right. IP controls are approachable but brittle under network churn; mTLS has a cleaner boundary only when issuance, rotation, revocation, and endpoint custody are operationally sound.

## 10. A 300k-line Zig desktop environment

**[Hacker News / EN]** [View rediwm](https://github.com/oxydizer/rediwm)

rediwm is a Zig desktop environment with its own compositor and GUI toolkit. It is not a production recommendation, but it is a compelling systems project for seeing how input, windows, rendering, and resource lifetimes interact below the application layer.

## Editor's note

The two reads to prioritize are the failover practice and MCP's release cadence: one is about proving recovery, the other about making ecosystem change predictable. Anthropic News was reachable, but had no verifiable technical post from the last 24 hours, so this issue does not pad the list with older news.
