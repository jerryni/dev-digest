---
title: "12月22日 · 今日のテック厳選"
date: 2026-12-22T07:00:00+09:00
draft: false
tags: ["digest", "2026-12", "security", "ai", "developer-tools"]
categories: ["daily"]
summary: "開発ツールの更新と、その周辺にある安全性を取り上げます。AI の導入を進めるチームほど、依存関係とレビュー手順の確認が大切です。"
---

# 12月22日 · 今日のテック厳選

## 本日のサマリー

開発ツールの更新と、その周辺にある安全性を取り上げます。AI の導入を進めるチームほど、依存関係とレビュー手順の確認が大切です。

## 記事一覧

### 1. Git 2.98 の変更点 [HN]

[記事を読む](https://blog.github.com/open-source/git/highlights-from-git-2-98/)

GitHub が Git の新バージョンの変更点を整理しています。組織の開発環境に導入する前に、既存の自動化との互換性を確認しましょう。

### 2. Agent Skills を使った情報窃取キャンペーン [HN]

[記事を読む](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)

JFrog がスキル配布を悪用したキャンペーンを報告しています。ランキングだけで信頼せず、配布元と実行権限を確認したいところです。

### 3. AI IDE のフォルダー読み込みに潜むリスク [HN]

[記事を読む](https://pluto.security/blog/ai-ides-zero-click-rce/)

複数の AI IDE でフォルダーを開く操作に関連する脆弱性が報告されました。外部リポジトリを扱う前に、各製品の修正状況を確認してください。

### 4. Datasette Files でファイルを扱う [Simon Willison]

[記事を読む](https://simonwillison.net/2026/Dec/21/datasette-files/)

Simon Willison が Datasette Files を紹介しています。データと関連ファイルを一緒に扱う際の設計を考える材料になります。

### 5. JetBrains Focus が発表 [Publickey]

[記事を読む](https://www.publickey1.jp/blog/26/jetbrainsidejetbrains_focusai.html)

JetBrains Focus は多言語対応と AI エージェント統合を打ち出した新 IDE です。既存製品からの移行を考える際は、プラグインやチーム設定も確認したいです。

### 6. AI 駆動開発の認知負荷を下げる工夫 [Zenn]

[記事を読む](https://zenn.dev/choimake/articles/ai-dev-cognitive-load-tips)

著者が AI 駆動開発で認知負荷を抑えるための工夫を紹介しています。タスクの切り方やレビューの進め方を見直すきっかけになります。

### 7. Claude Opus 5.6 と Sonnet 5.6 が登場 [Anthropic]

[記事を読む](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)

Anthropic はコード、分析、ビジュアル作業を対象とする新モデルを発表しました。導入判断には自社のタスクとコスト条件での評価が必要です。

## 編集後記

まず悪意あるスキルと IDE の脆弱性に関する報告をおすすめします。V2EX の人気記事には今回の基準に合う技術記事が見つからず、質を優先して7本に絞りました。

— Dev Digest 编辑
