---
title: "December 2 · Today's 10 Dev Picks"
date: 2026-12-02T07:00:00+09:00
draft: false
tags: ["digest", "2026-12", "ai", "developer-tools", "cloud", "security"]
categories: ["daily"]
summary: "Type checking, data ingestion, and formal verification all point to the same engineering need: make capable systems governable."
---

## Today at a glance

Today's list is about operationalizing intelligence. Fast developer feedback, portable analytics, and agent-assisted work all become more useful once their failure modes, proof obligations, and migration paths are explicit. The through-line is less model novelty than engineering control.

## Picks

### 1. [ty 1.0: Fast Python type checking and a language server](https://astral.sh/blog/ty-1-0)

`HN · EN`

Astral has released ty 1.0, positioning it as a fast Python type checker and language server. In mature Python codebases, latency in the editor can matter as much as a checker’s theoretical coverage. Try it against a representative repository before changing CI policy: diagnostic compatibility and developer-loop speed are the useful measurements.

### 2. [Large CSV imports in Datasette](https://simonwillison.net/2026/Dec/1/large-csv-imports-in-datasette-datasette-advent-day-1/)

`Simon Willison · EN`

Simon Willison writes through a real large-CSV import workflow in Datasette. The interesting problems are familiar and unglamorous: encoding, partial failure, progress reporting, and what happens after an interrupted run. Those details are the difference between a demo-friendly data tool and one a team can trust.

### 3. [Claude-BugHunter packages AI-assisted security investigation](https://github.com/elementalsouls/Claude-BugHunter)

`GitHub Trending · EN`

Claude-BugHunter is trending as a Claude Code skill bundle for bug hunting and external red-team work. Its useful premise is procedural: make investigation patterns and evidence collection explicit instead of treating an agent as an oracle. Teams should still evaluate the rule corpus, permissions, and human review gates before pointing it at real systems.

### 4. [Amazon Ergo, an open-weights model for development and agents](https://www.aboutamazon.com/amazon-ergo)

`HN · AI model`

Amazon introduced Ergo as a fast, cost-conscious open-weights model aimed at software development and AI agents. Open weights can change deployment and customization choices, but they also move evaluation, serving, and governance work onto the adopter. The right first question is how it performs on your own tasks, not where it lands on a generic chart.

### 5. [AWS adopts DuckDB SQL across analytics services](https://www.publickey1.jp/blog/26/awsduckdb_sqlawsamazon_athenaamazon_emramazon_redshift.html)

`Publickey · JA`

AWS says it will use DuckDB SQL as a shared analytics language across Athena, EMR, and Redshift. A common dialect can remove a surprising amount of friction for data teams moving between engines. It does not erase differences in execution, cost, security controls, or supported functions, so migration tests still need to be workload-specific.

### 6. [Project C2 brings Lean-style proof to agent debugging](https://www.publickey1.jp/blog/26/awsproject_c2ailean.html)

`Publickey · JA`

AWS’s Project C2 proposes generating Lean code from specifications and source code to formally validate debugging conclusions. Agent coding makes this a sharper question: producing a plausible patch is cheap; establishing that it preserves the required properties is not. This is likely to matter first in high-assurance domains, but the design direction is broadly relevant.

### 7. [The engineering details behind a correct Passkey implementation](https://zenn.dev/)

`Zenn · JA`

A popular Zenn post argues that Passkeys are excellent only when implemented correctly. The protocol handshake is the easy part; account recovery, device changes, and coexistence with older login methods determine whether users can actually complete the journey. Review those paths before calling an authentication migration done.

### 8. [Why put AG-UI between an agent and the screen](https://zenn.dev/)

`Zenn · JA`

This Zenn discussion makes the case for an AG-UI layer between agents and application interfaces. Streaming state, tool execution, and human approval become hard to test when they leak directly into view state. Even without adopting a particular protocol, defining an event contract early keeps agent UX maintainable.

### 9. [V2EX debates TypeScript and Java after Vibe Coding](https://www.v2ex.com/t/1261150)

`V2EX · ZH`

The thread asks why TypeScript enthusiasm and Java skepticism are being reframed in the era of Vibe Coding. The durable question is not language tribalism: when generated code volume rises, types, conventions, and review systems carry more of the quality burden. A language ecosystem is partly a control surface for that burden.

### 10. [Huncrow, a lightweight code editor rendered in Go](https://www.v2ex.com/t/1261432)

`V2EX · ZH`

Huncrow is presented as a lightweight, pure-Go rendered editor with fast startup, low memory use, LSP, and Git support. It is interesting as an architecture study even if it never replaces a primary IDE. Small tools make their dependency and performance trade-offs unusually visible.

## Editor's note

The common theme is turning capability into constraint: ty and Datasette improve the day-to-day loop, while DuckDB SQL and Project C2 push standardization and proof further into the platform. Read Project C2 for the long-term argument and ty 1.0 for an immediately testable one. Anthropic News was reachable, but did not show a suitable technical release from the last 24 hours, so it was not padded into the issue.
