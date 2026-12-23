---
title: "December 23 · Today's Dev Picks"
date: 2026-12-23T07:00:00+09:00
draft: false
tags: ["digest", "2026-12", "databases", "ai"]
categories: ["daily"]
summary: "Database recovery, model data retention, and Python tooling updates."
---

## Today at a glance

Recovery precision and data retention are both operational promises worth testing against real requirements. Today's smaller selection also includes two updates from the Python tooling ecosystem.

## Picks

### Aurora DSQL adds nanosecond point-in-time recovery · Publickey

[Read the report](https://www.publickey1.jp/blog/26/amazon_aurora_dsql.html)

Aurora DSQL now supports specifying recovery points at nanosecond precision. Precision alone does not establish a recovery time objective: exercise the restore procedure against your own workload.

### OpenRouter introduces Verified ZDR · Hacker News

[Read the announcement](https://openrouter.ai/blog/announcements/verified-zdr/)

OpenRouter describes a verified zero-data-retention offering. Check the provider coverage and actual terms before treating a routing configuration as a data-governance control.

### Datasette export plugin reaches 0.3a3 · Simon Willison

[Read the release](https://simonwillison.net/2026/Dec/22/datasette-export-database/)

The Datasette database export plugin has a new prerelease. For teams distributing datasets, it is a useful prompt to revisit export automation and compatibility before upgrading.

### asgi-gzip 0.4 released · Simon Willison

[Read the release](https://simonwillison.net/2026/Dec/22/asgi-gzip/)

The ASGI compression component has a new release. Measure the bandwidth savings against CPU use and latency under your own traffic rather than assuming compression is free.

## Editor's note

Four items made the cut today; V2EX, Zenn, GitHub Trending and Anthropic did not yield a suitable fresh pick. Start with DSQL recovery and OpenRouter's retention terms if you own production data. — Dev Digest editor
