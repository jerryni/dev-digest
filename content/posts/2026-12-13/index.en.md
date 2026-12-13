---
title: "December 13 · Today's 10 Dev Picks"
date: 2026-12-13T07:00:00+09:00
draft: false
tags: ["digest", "2026-12", "ai", "security", "formal-methods"]
categories: ["daily"]
summary: "Proofs, patches, and operational boundaries lead a day about making AI and complex systems more accountable."
---

# December 13 · Today's 10 Dev Picks

## Today at a glance

Today is less about a shiny assistant feature than about verification and boundaries. Mathematical claims need checking, smart-home fixes need installing, and AI-written code needs a specification that can push back. The practical question is how to turn useful automation into an operation a team can reproduce.

## The picks

### 1. OpenAI's abc conjecture preprint reaches Hacker News
*Source: Hacker News · [Read](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf)*

OpenAI's preprint on the abc conjecture is drawing strong attention on Hacker News. The engineering lesson is not that an AI produced a striking result; it is whether intermediate claims can be independently checked, reproduced, and maintained over time.

### 2. A critical Home Assistant security update
*Source: Hacker News · [Read](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/)*

Home Assistant 2026.12.2 is labeled a critical security update. If your setup touches the public internet, cameras, or voice services, verify affected versions and the upgrade path, then check reverse proxies, backups, and add-on compatibility. This is not a patch to defer casually.

### 3. Datasette adds Bluesky sign-in and explains permissions
*Source: Simon Willison · [Read](https://simonwillison.net/2026/Dec/12/sign-in-with-bluesky/)*

Simon Willison introduces a Bluesky authentication plugin for Datasette alongside a walkthrough of its permissions model. Connecting a third-party identity is the easy part; visibility rules, revocation, and audit retention are the pieces that make a data tool safe to operate.

### 4. V2EX discusses GPT-6.3 Astra and domestic models
*Source: V2EX · [Discussion](https://www.v2ex.com/t/1264108)*

Developers are comparing the practical feel of Astra with domestic models on V2EX. It is not a benchmark, but it is a useful reminder to put real codebases, tool-call reliability, regional availability, and total cost into the same evaluation—not just a public leaderboard.

### 5. Choosing a quiet home-lab server
*Source: V2EX · [Discussion](https://www.v2ex.com/t/1264068)*

This thread asks how to build a server-room-like machine that can live quietly at home. For a NAS or local inference box, CPU and RAM are only the start: fan curves, disk vibration, idle draw, remote management, and power recovery determine whether it remains useful.

### 6. The double nondeterminism of AI-driven development
*Source: Zenn · [Read](https://zenn.dev/karamage/articles/b43b54961559ea)*

The article separates variability in model output from variability in the execution environment. Fixed prompts do not solve changing dependencies, networks, and tools. Preserve inputs, tool versions, test results, and human decisions together if you want failures to be diagnosable.

### 7. Aligning AI-generated code with Lean 4 and PBT
*Source: Zenn · [Read](https://zenn.dev/lambda_funtaro/articles/lean4-spec-and-impl-separation)*

This piece considers Lean 4 and property-based testing as ways to align generated implementations with their specifications. Rather than guessing whether a model understood each line, state invariants and generate counterexamples. That is especially valuable for payments, authorization, and state machines.

### 8. Cloudflare's security-audit-skill trends on GitHub
*Source: GitHub Trending · [Repository](https://github.com/cloudflare/security-audit-skill)*

security-audit-skill turns audit steps and independently verifiable findings into an explicit workflow. Agents can gather evidence faster, but someone still needs to own the threat model, severity call, and remediation sign-off. Those accountability points matter more than a polished report.

### 9. Hermes Agent enters GitHub Trending
*Source: GitHub Trending · [Repository](https://github.com/NousResearch/hermes-agent)*

Nous Research's Hermes Agent is trending today. Before giving any agent framework production credentials, run a full task chain in an isolated environment and observe permissions, failure recovery, log redaction, and token cost. The demo path is rarely the operating path.

### 10. CopilotKit OpenBot targets embedded assistants
*Source: GitHub Trending · [Repository](https://github.com/CopilotKit/OpenBot)*

OpenBot is attracting attention as a way to embed an AI assistant in an application. Wiring up the interface is quick; defining where data travels, which tool actions need approval, and how users can distinguish retrieval from action is the product work that follows.

## Editor's note

The common thread is placing capability inside constraints: proof tools, security patches, permissions, and reproducible records all do that work. Publickey and Anthropic had no fresh technical item to select today; the remaining sources were fetched. Read the Home Assistant advisory for immediate action, then the Lean 4 piece for a longer-term design habit.
