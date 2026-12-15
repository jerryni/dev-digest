---
title: "December 15 · Today's 10 Dev Picks"
date: 2026-12-15T07:00:00+09:00
draft: false
tags: ["digest", "2026-12", "ai", "security", "developer-tools"]
categories: ["daily"]
summary: "Agent-assisted media work, visible data refactors, and new web distribution paths all need explicit operational boundaries."
---

# December 15 · Today's 10 Dev Picks

## Today at a glance

Today's useful signal is in the workflow layer: agent-assisted video work, a GUI for a risky but common data refactor, and a lower-friction install path for web apps. The security counterweight is a reminder that hardware sensors can be an input surface too. Capability is easy to demo; controllable capability is the real engineering task.

## The picks

### 1. Skydive brings coding agents into video editing
*Source: Hacker News · [Read](https://openai.com/index/meet-skydive/)*

Skydive is presented as a video-creation environment that connects assets and editing work to an agent workflow. The interesting question is not whether an agent can produce a clip, but whether inputs, permissions, and render steps remain legible. Teams considering it should confirm export formats and an audit trail before making it part of production.

### 2. KeyTremor explores keystroke inference from MacBook motion sensors
*Source: Hacker News · [Read](https://github.com/ds-kimi/keytremor)*

KeyTremor demonstrates inference of keyboard input from built-in motion-sensor signals. It is not evidence that every Mac is immediately compromised, but it is a useful reminder that seemingly harmless sensor APIs can enlarge the attack surface. High-risk environments can use it to revisit browser permissions, background processes, and patch posture.

### 3. Datasette exposes column extraction as a visible refactor
*Source: Simon Willison · [Read](https://simonwillison.net/2026/Dec/14/refactoring-tables/)*

Simon Willison shows an extract-columns feature for Datasette that turns part of a denormalized table into a related foreign-key table. The underlying sqlite-utils mechanism already existed; the interface makes the transformation easier to review. Use a copy first, and validate constraints, indexes, and rollback before touching operational data.

### 4. PokoShot aims to consolidate macOS capture and recording
*Source: V2EX · [Discussion](https://www.v2ex.com/t/1264572)*

PokoShot is introduced as a macOS tool intended to cover screenshot, annotation, and screen-recording jobs now spread across several apps. Consolidation reduces context switching, but it also centralizes sensitive screen and file permissions. Evaluate output formats, redaction support, and local storage behavior with realistic material.

### 5. Choosing an open-source IDE still starts with reading code
*Source: V2EX · [Discussion](https://www.v2ex.com/t/1264472)*

A V2EX discussion asks which recent open-source IDE or editor is actually best for navigating code. Agent features are secondary to jump-to-definition, search latency, indexing resilience, and remote-work ergonomics. A half-hour read-through of a real repository is a better evaluation than comparing feature lists.

### 6. Web Install API simplifies an install button for web apps
*Source: Publickey · [Read](https://www.publickey1.jp/blog/26/webweb_install_apichromeedge.html)*

The Web Install API available in Chrome and Edge makes it easier to offer a direct install path for a web app. That could reduce distribution friction for internal tools, but offline behavior, update cadence, and post-uninstall data semantics still need product decisions. Treat it as progressive enhancement, not an automatic native-client replacement.

### 7. Datadog open-sources PG Proxy for larger PostgreSQL deployments
*Source: Publickey · [Read](https://www.publickey1.jp/blog/26/postgresqlpg_proxydatadog.html)*

Datadog has open-sourced PG Proxy, a Go PostgreSQL proxy combining pooling, load balancing, and health checks. A proxy can remove repeated application-side plumbing while becoming a new performance and failure domain. Test connection exhaustion, failover, and observability before using it as shared infrastructure.

### 8. Hyperframes packages AI video editing as an open-source project
*Source: GitHub Trending · [Repository](https://github.com/heygen-com/hyperframes)*

Hyperframes is trending as an open-source AI video editor designed to work with tools such as Claude Code and Codex. It is another sign that code generation and rendering are converging into a single workstation. Asset rights, render cost, and a reviewable record of generated actions deserve design attention early.

### 9. Context Mode keeps agent tool output outside the context window
*Source: GitHub Trending · [Repository](https://github.com/mksglu/context-mode)*

Context Mode stores tool output in a local sandbox and SQLite FTS5 index, retrieving it instead of perpetually stuffing logs into the prompt. That can reduce noise in long-running tasks, but recall quality and sensitive-log retention become correctness concerns. Define indexed directories and lifecycle rules before applying the pattern to real projects.

### 10. OpenAI skills makes reusable workflows easier to inspect
*Source: GitHub Trending · [Repository](https://github.com/openai/skills)*

OpenAI's skills catalog has reached GitHub Trending, offering a route for packaging task-specific workflows as reusable capabilities. A useful skill needs clear inputs, permissions, and failure modes, not just an appealing prompt. Review scripts, network calls, and write scopes as you would any other dependency.

## Editor's note

The thread today is making automation inspectable: data changes should be reversible, agent logs retrievable, and install flows designed for a lifecycle. Zenn was reachable but did not surface a suitable fresh technical article, and Anthropic's newsroom had no clearly current technical announcement to select. Read KeyTremor for a boundary check, then the Datasette item for a compact example of making a powerful operation more reviewable.
