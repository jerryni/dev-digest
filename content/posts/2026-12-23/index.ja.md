---
title: "12月23日 · 今日のテック厳選"
date: 2026-12-23T07:00:00+09:00
draft: false
tags: ["digest", "2026-12", "databases", "ai"]
categories: ["daily"]
summary: "データベースの復旧、データ保持、Python向けツールの更新を紹介します。"
---

## 本日のサマリー

復旧時刻の指定と、AIサービスに渡すデータの扱いが今日の焦点です。運用要件とサービスの設定を照らし合わせる機会にしてください。

## 記事

### Aurora DSQL がナノ秒単位の時点復旧に対応 · Publickey

[記事を読む](https://www.publickey1.jp/blog/26/amazon_aurora_dsql.html)

Aurora DSQL でナノ秒単位の時刻を指定したポイントインタイムリカバリが利用可能になりました。復旧の粒度に加え、実際に必要な復旧時間を訓練で確認したいところです。

### OpenRouter の Verified ZDR · Hacker News

[発表を読む](https://openrouter.ai/blog/announcements/verified-zdr/)

OpenRouter がデータ保持に関する Verified ZDR を発表しました。社内情報をモデルに送る前に、対象プロバイダーと適用条件を確認しておくと安心です。

### Datasette のデータベース出力プラグインが更新 · Simon Willison

[リリースを読む](https://simonwillison.net/2026/Dec/22/datasette-export-database/)

データベース出力プラグインの 0.3a3 が公開されました。データ公開の作業を自動化している場合は、導入前に既存環境との互換性を確認してください。

### asgi-gzip 0.4 が公開 · Simon Willison

[リリースを読む](https://simonwillison.net/2026/Dec/22/asgi-gzip/)

ASGI 向け圧縮コンポーネントの新バージョンです。通信量の削減と CPU 使用量のトレードオフは、実際のワークロードで測定する必要があります。

## 編集後記

本日は品質を優先して4本に絞りました。V2EX、Zenn、GitHub Trending、Anthropic からは適切な新着を選べませんでした。まずは復旧の選択肢とデータ保持条件の2件をご覧ください。——Dev Digest 編集
