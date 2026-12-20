---
title: "December 20 · Today's 10 Dev Picks"
date: 2026-12-20T07:00:00+09:00
draft: false
tags: ["digest", "2026-12", "developer-tools", "open-source", "web"]
categories: ["daily"]
summary: "Licensing, accessible tooling, durable data apps, and practical agent assets lead today's reading."
---

# December 20 · Today's 10 Dev Picks

## Today at a glance

Today's list is unusually concrete: a license that excludes Claude, a blind developer's account of reading code, and tools that keep data and review evidence close to the work. The common thread is engineering boundaries—who may automate, who can access the result, and what context survives after the tab is closed.

## Picks

### 1. MIT + NO CLAUDE License

**[HN]** [Read the license](https://github.com/the-shop/mitnc)

MITNC-1.0 pairs permissive MIT-style terms with a restriction aimed at Claude use. It is a sharp example of maintainers trying to express a model-specific preference through licensing. Before copying it, have counsel check compatibility and enforceability; the important signal is that AI-use policy is becoming part of project governance.

### 2. What code looks like when you're blind

**[HN]** [Read the post](https://quin.fyi/posts/what-code-looks-like.html)

This firsthand account makes code navigation through a screen reader tangible rather than abstract. Semantic naming, predictable structure, and tooling that does not assume visual scanning become core developer-experience concerns. It is worth reading before the next editor, terminal, or review-workflow redesign.

### 3. How datasette.io is built on Datasette

**[Simon Willison]** [Read the post](https://simonwillison.net/2026/Dec/19/datasette-io/)

Simon Willison walks through datasette.io, its Advent calendar, and transcript pages, including where MacWhisper and Claude Code fit. The valuable pattern is a site that treats its own structured data engine as the publishing substrate. Small teams can learn from the tight loop between data model, static output, and maintainable source repository.

### 4. NativeWarden, a native cross-platform Bitwarden desktop client

**[V2EX]** [Read the thread](https://www.v2ex.com/t/1265858)

The V2EX thread introduces NativeWarden, an open-source native desktop client for Bitwarden across platforms. Password-manager clients are a high-trust category, so an appealing UI is only the beginning: auditability, vault-handling boundaries, and update provenance deserve equal scrutiny. For Chinese-speaking teams, it is also a useful reminder to evaluate regional network and desktop workflow fit alongside features.

### 5. Developers compare local-model workflows

**[V2EX]** [Read the thread](https://www.v2ex.com/t/1265956)

The discussion asks a plain question: are people actually running models locally? It surfaces the practical trade-offs—GPU availability, privacy, latency, and the friction of maintaining a local stack. Treat community anecdotes as discovery leads, then benchmark against your own prompts and hardware before moving sensitive coding work off hosted APIs.

### 6. Pull request artifacts arrive in public preview

**[Publickey]** [Read the post](https://www.publickey1.jp/blog/26/githubpull_request_artifacts.html)

GitHub's new Pull request artifacts tab can attach Markdown or HTML evidence, demos, and visual reports to a particular commit. That can make benchmark outputs and migration checks reviewable where the decision happens instead of leaving them scattered in expiring CI links. Japanese teams with evidence-heavy approvals should test how this fits their review records.

### 7. Web Install API reduces PWA install friction

**[Publickey]** [Read the post](https://www.publickey1.jp/blog/26/webweb_install_apichromeedge.html)

Chrome, Edge, and major Chromium browsers now expose Web Install API for an explicit install path from a Web app. It does not turn a site into a good desktop app by itself—offline behavior, icons, and lifecycle design still matter. It does make the product decision more visible to users who prefer an app-like entry point.

### 8. Team skills as versioned engineering assets

**[GitHub Trending]** [Read the repository](https://github.com/mattpocock/skills)

This repository shares practical agent skills from a real `.agents` directory. Its useful idea is organizational: store recurring debugging, testing, and release knowledge where it can be reviewed and improved like code. Give such assets the same least-privilege and change-review discipline as any other repository automation.

### 9. PhysicsNeMo for Physics-AI workloads

**[GitHub Trending]** [Read the repository](https://github.com/NVIDIA/physicsnemo)

NVIDIA's PhysicsNeMo is an open-source framework for researching, training, and deploying Physics-AI models. The repository is a signal that scientific ML workflows continue to converge on reusable engineering infrastructure. Its value depends on reproducible data, validation against physical constraints, and a compute budget that matches the experiment.

### 10. Gemini skills for API and agent integration

**[GitHub Trending]** [Read the repository](https://github.com/google-gemini/gemini-skills)

Google's Gemini skills repository collects patterns for the API, SDK, and model or agent interactions. Reusable integration examples can shorten the time from prototype to a consistent team setup. Still inspect permission scope, tool error handling, and version assumptions before turning a sample into production policy.

## Editor's note

Read the accessibility account and the Datasette architecture piece first: both show how much technical quality depends on the path through a system, not merely its output. Zenn and Anthropic were reachable today but did not surface a fresh developer-facing item strong enough to displace these ten.
