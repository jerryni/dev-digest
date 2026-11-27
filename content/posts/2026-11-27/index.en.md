---
title: "November 27 · Today's 10 Dev Picks"
date: 2026-11-27T07:00:00+09:00
draft: false
tags: ["digest", "2026-11", "ai", "developer-tools", "infrastructure"]
categories: ["daily"]
summary: "Local-first data movement, agent interfaces, and operational AI policy shape today's reading list."
---

# November 27 · Today's 10 Dev Picks

## Today at a glance

Today’s useful signal is in the interfaces around AI: how tools expose work, how data moves between machines, and how policy becomes an engineering constraint. The recurring question is practical: can a team adopt the capability without losing the ability to inspect and reverse it?

## 1. sqlite3_rsync: remote-copy tooling for SQLite

**[Simon Willison / EN]** [Read the post](https://simonwillison.net/2026/Nov/26/sqlite3-rsync/)

SQLite’s single-file model remains compelling until replication enters the picture. This walkthrough is a good reminder that simple deployment artifacts can enable refreshingly direct backup and transfer workflows. Test the conflict and interruption paths before treating file movement as replication.

## 2. Intel One Mono is still a fine coding-font choice

**[Hacker News / EN]** [Explore the project](https://github.com/intel/intel-one-mono)

The renewed attention to Intel One Mono is a small but worthwhile productivity story: typography affects scanning, punctuation recognition, and fatigue. It is also open source, which makes licensing and organization-wide rollout less awkward. Evaluate it with the languages and terminals your team actually uses.

## 3. Superpowers puts repeatable procedures around coding agents

**[GitHub Trending / EN]** [Explore the repository](https://github.com/obra/superpowers)

`obra/superpowers` is trending because it treats agent performance as a process problem. Reusable discovery, testing, and review procedures can be more durable than a clever prompt. The engineering work is to map those procedures to real CI gates and least-privilege credentials.

## 4. MyDB: a V2EX builder’s AI-assisted database experiment

**[V2EX / ZH]** [Join the discussion](https://www.v2ex.com/t/1259897)

The author presents MyDB as an AI-coded, MySQL-compatible database and claims substantial performance gains. Treat the numbers as a starting point for questions about workload, durability, SQL coverage, and failure recovery. The interesting part is how quickly agents now make ambitious systems experiments possible.

## 5. A macOS plugin bundle for Antigravity workflows

**[V2EX / ZH]** [Join the discussion](https://www.v2ex.com/t/1260183)

This open-source bundle combines a backend browser plugin with routing support for Antigravity use on macOS. Tooling that bridges browsers and agents is convenient precisely because it can touch broad user context. Inspect permissions, destination routing, and data boundaries before installing it on a work machine.

## 6. Skills over MCP extends the protocol beyond tool connection

**[Publickey / JA]** [Read the article](https://www.publickey1.jp/blog/26/mcpskills_over_mcpmcp.html)

Skills over MCP proposes carrying guidance for using tools, not merely their schemas. That could reduce duplicated client prompts and make integrations more consistent. It also means the instruction layer becomes part of the dependency supply chain and deserves versioning and review.

## 7. ExtendDB 1.0 brings a DynamoDB-compatible database local

**[Publickey / JA]** [Read the article](https://www.publickey1.jp/blog/26/awsdynamodbextenddb10.html)

ExtendDB 1.0 aims to make DynamoDB-compatible development possible on a local machine. Faster local feedback is useful, especially in CI, but compatibility should be verified against the limits and consistency behavior that matter in production. Keep a production-like validation stage in the pipeline.

## 8. Anthropic updates its usage policy

**[Anthropic News / EN]** [Read the update](https://www.anthropic.com/news/2026-usage-policy-update)

Usage policies are product requirements for teams embedding frontier models, not just legal footer text. Review where your application’s workflows, user instructions, and audit trails intersect with the revised boundaries. A policy change is easiest to handle when moderation and fallback behavior are explicit in code.

## 9. Anthropic expands AI for Science work with research institutions

**[Anthropic News / EN]** [Read the announcement](https://www.anthropic.com/news/ai-for-science-expands-foundations-research-institutions)

The announcement focuses on extending AI-for-science work to foundations and research institutions. For engineers, the relevant question is reproducibility: models can accelerate hypothesis generation, but data provenance and human review still determine whether results travel. Research partnerships need those controls before they need another chat interface.

## 10. Anthropic donates Agent Skills to the Agentic AI Foundation

**[Anthropic News / EN]** [Read the announcement](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation)

Donating Agent Skills to an open foundation is a notable push toward portable agent procedures. Shared formats can lower integration friction across runtimes, but standards do not erase trust decisions. Keep provenance, permission scope, and rollout controls visible when importing skills from any ecosystem.

## Editor's note

Today’s list is about turning agent capability into something a team can operate: portable skills, explicit policies, observable browser tooling, and testable data paths. Start with the sqlite3_rsync post for a concrete systems read, then review Skills over MCP before adopting another agent integration. Zenn was reachable today, but its homepage surfaced event and promotional material rather than a sufficiently verifiable technical item, so it was not forced into the selection.
