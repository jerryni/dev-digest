---
title: "December 5 · Today's 10 Dev Picks"
date: 2026-12-05T07:00:00+09:00
draft: false
tags: ["digest", "2026-12", "ai", "security", "developer-tools", "testing"]
categories: ["daily"]
summary: "Post-quantum migration, agent evaluation, and automation all demand workflows that can be tested and reversed."
---

# December 5 · Today's 10 Dev Picks

## Today at a glance

Today is less about a new model than the operational friction around capable systems. Post-quantum changes reach Git and SSH, agent benchmarks are moving toward real-world tasks, and even job scheduling needs a fallback plan. The useful common thread is instrumentation: know what ran, what it touched, and how to back out.

## Today's picks

### 1. [Did AI rediscover a cryptographic attack NSA had known since 2015?](https://an.dywa.ng/ecc.html) · Hacker News

This analysis compares an apparent AI discovery with known elliptic-curve cryptanalysis. The important question is not whether the headline is exciting, but whether the assumptions and evidence survive independent review. Treat model output as a lead for security research, not as a security finding by itself.

### 2. [What broke when I enabled PQC for Git and SSH](https://nordlenord.github.io/my-shared-notes/?id=f86ed9e6f4ac17225617717a5a14255f) · Hacker News

Post-quantum migration reaches far beyond an algorithm choice: key formats, CI images, proxies, and aging clients can all be the weak link. This is a useful reminder to rehearse clone, signing, deployment, and rollback in a representative environment. Compatibility coverage should be a release metric, especially for distributed teams.

### 3. [Make Me a Million-Bench: a benchmark where AIs build companies in the real world](https://andonlabs.com/evals/mmm-bench) · Hacker News

Million-Bench pushes agent evaluation beyond a static question set toward tasks with execution and feedback. That also makes environment variance, permissions, evaluator intervention, and reward design part of the result. Read the failure cases and guardrails alongside the score.

### 4. [Infisical: secrets, certificates, access, and AI agents](https://github.com/Infisical/infisical) · GitHub Trending

The trending project puts secrets and access management in the same conversation as agents. Once an agent can call tools, credential lifetime, auditability, and least privilege stop being background platform concerns. Before adopting it, verify exactly which service identities can access what and whether secrets can enter model context.

### 5. [OMLX: local model inference for Apple Silicon](https://github.com/jundot/omlx) · GitHub Trending

Local inference remains useful for private prototypes, offline work, and latency-sensitive developer tooling. Hardware affinity is only the start: memory pressure, concurrency, model licenses, and update paths determine whether it is usable. Define the workloads that actually need to remain local before evaluating it.

### 6. [Datasette in WebAssembly using Datasette Lite](https://simonwillison.net/2026/Dec/4/datasette-lite/) · Simon Willison

Simon Willison walks through running Datasette in the browser with WebAssembly and Pyodide. It makes data exploration easier to share, while moving responsibility for data size, caching, and access control closer to the user. Great for an inspectable prototype; not a shortcut around server-side governance.

### 7. [An offline 2.5D home-organizing journal built with SwiftUI Canvas](https://www.v2ex.com/t/1262387) · V2EX

This indie project combines on-device vision processing with a fully offline SwiftUI Canvas experience. It is a compact example of how a clear local-first boundary can be a product advantage, not merely a privacy claim. Backup and device-migration paths need to be part of that boundary from day one.

### 8. [What developers actually use for desktop voice input](https://www.v2ex.com/t/1262345) · V2EX

The thread is ordinary on the surface, but input tooling shapes accessibility and daily throughput. If dictated text reaches code, tickets, or customer data, privacy terms, offline behavior, and application compatibility matter alongside recognition quality. Run a short test with your own vocabulary and noisy environment.

### 9. [Measuring Skills and MCP behavior on an agent platform](https://zenn.dev/google_cloud_jp/articles/8a7c677525092b) · Zenn

This version-specific field test looks at Skills, MCP, and observed agent behavior. It makes the practical case for measuring tool-call counts, latency, and output variance instead of judging an integration from one demo. Add those observations to existing quality gates before broadening adoption.

### 10. [Running E2E tests with a Claude Code subscription](https://zenn.dev/ubie_dev/articles/ec5badae9082af) · Zenn

The article explores using a subscription through an external agent harness for E2E work. A successful first run is the easy part; logs, retry policy, cost ceilings, and human approval are the operational design. Start with constrained permissions whenever tests can touch real systems.

## Editor's note

Read the Git/SSH post-quantum migration report next to Million-Bench: one exposes compatibility debt, the other evaluation debt, and both become visible only in real systems. Distribution today: 3 EN, 2 ZH, 2 JA, and 3 wildcard picks. Publickey and Anthropic were reachable, but neither provided a verifiable technical update from the last 24 hours, so neither was padded into the list.
