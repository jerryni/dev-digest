---
title: "December 19 · Today's 10 Dev Picks"
date: 2026-12-19T07:00:00+09:00
draft: false
tags: ["digest", "2026-12", "ai", "developer-tools", "open-source"]
categories: ["daily"]
summary: "Formal verification limits, review evidence, agent workflows, and Web distribution are the practical themes today."
---

# December 19 · Today's 10 Dev Picks

## Today at a glance

The interesting thread today is operational trust: a verified parser can still have gaps, and a review is stronger when its evidence stays attached to the change. Add in reusable agent workflows and easier Web installs, and this is a good set of small, concrete decisions for engineering teams.

## Picks

### 1. Three bugs in Anthropic's verified Rattle parser

**[HN]** [Read the post](https://modulovalue.com/blog/bugs-in-a-verified-parser/)

The author documents three bugs in Anthropic's Rattle parser despite its formal-verification story. The useful lesson is not that verification failed, but that specifications, implementations, and proof scope can diverge. Treat this as a practical audit prompt for any security-sensitive parser: ask precisely what the proof covers.

### 2. Mistral 5 Nano at 107.9 tok/s on one RTX 3090

**[HN]** [Read the repository](https://github.com/V3sr/chonk.cpp)

chonk.cpp reports a single-RTX-3090 experiment running Mistral 5 Nano 95B at high throughput. Quantization, context length, and measurement method matter, so the headline number is not a capacity plan. It is still a useful signal that local inference performance is increasingly an engineering-configuration problem, not just a model-size problem.

### 3. Search and import open data directly into Datasette

**[Simon Willison]** [Read the post](https://simonwillison.net/2026/Dec/18/search-open-data-portals/)

Two new Datasette plugins connect Socrata open-data search with importing CSV, TSV, and JSON URLs into a table. The move is modest but sharp: it shortens the distance from finding public data to exploring it. Internal data platforms can borrow the idea without rebuilding their warehouse.

### 4. V2EX asks whether token efficiency matches task efficiency

**[V2EX]** [Read the thread](https://www.v2ex.com/t/1265602)

The thread compares the feeling of high token use with actual time to a useful result across models. That is a better framing than throughput alone for coding agents. Evaluate first-token latency, tool-call loops, acceptance rate, and total cost together before standardizing on a model.

### 5. A community pointer to a JEPA representation-learning project

**[V2EX]** [Read the thread](https://www.v2ex.com/t/1265850)

This post points readers to ZJU3DV/SADL as an open-source lead related to JEPA-style representation learning. It is a useful discovery signal, not a benchmark claim. Start with the code, data, license, and reproduction path before drawing conclusions about capability.

### 6. GitHub previews artifacts attached to pull requests

**[Publickey]** [Read the post](https://www.publickey1.jp/blog/26/githubpull_request_artifacts.html)

GitHub's public-preview Pull request artifacts feature can attach Markdown or HTML analysis, demos, and visual reports to a specific commit. That keeps performance evidence and migration checks near the change under review instead of scattered across CI links and comments. Teams with evidence-heavy reviews should watch this closely.

### 7. Web Install API makes the app-install path more explicit

**[Publickey]** [Read the post](https://www.publickey1.jp/blog/26/webweb_install_apichromeedge.html)

Chrome, Edge, and major Chromium derivatives now support Web Install API, allowing a site to offer a direct installation affordance. It does not replace the work of offline support, icons, or lifecycle design for a PWA. It does remove one point of friction for Web tools that benefit from a desktop-like entry point.

### 8. Versioning agent skills as team engineering assets

**[GitHub Trending]** [Read the repository](https://github.com/mattpocock/skills)

Matt Pocock's skills repository shares practical skills from an `.agents` directory. The notable idea is organizational, not magical prompting: make testing, release, and debugging conventions inspectable and versioned. Adopt the pattern selectively, with the same review you would apply to any automation that receives repository access.

### 9. cinetic brings coding agents into motion-design builds

**[GitHub Trending]** [Read the repository](https://github.com/Leonxlnx/cinetic)

cinetic is a TypeScript project for producing cinematic launch films and motion design from code, directed by a coding agent. It is another example of agents reaching beyond source generation into reproducible media pipelines. Before using it for release work, pin down asset provenance, rendering environment, and deterministic build behavior.

### 10. OpenAI Plugins appears on the daily trending list

**[GitHub Trending]** [Read the repository](https://github.com/openai/plugins)

The OpenAI Plugins repository is trending today. Its surrounding protocol landscape will keep changing, but the repository remains a useful snapshot of how models discover and invoke external tools. For current integrations, copy the discipline around permissions, error paths, and visible user boundaries rather than any legacy interface.

## Editor's note

Read the Rattle post and the PR artifacts announcement first: one is about the boundary of a proof, the other about preserving evidence for a decision. Zenn was available but did not surface a fresh enough engineering item to displace these picks; Anthropic had no suitable developer-facing post from the last 24 hours.
