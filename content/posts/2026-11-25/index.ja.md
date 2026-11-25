---
title: "11月25日 · 今日のテック厳選10本"
date: 2026-11-25T07:00:00+09:00
draft: false
tags: ["digest", "2026-11", "ai", "security", "devtools"]
categories: ["daily"]
summary: "エージェントの運用設計、管理面の防御、ローカルで検証可能な基盤を追った一日です。"
---

## 本日のサマリー

今日はモデルの派手な比較より、AI エージェントを安全に運用するための設計が目立ちました。可観測性、権限、再現できる開発環境は、どれも導入後に慌てて足すには重い要素です。国内チームでは特に、契約・アカウントの可用性も運用要件に含めたいところです。

### 1. [LLM に起きた三つの転換点](https://simonwillison.net/2026/Nov/24/llm-inflection-points/)
`Simon Willison · AIエンジニアリング`

Simon Willison 氏がこの一年の LLM と coding agent の変化を三つの転換点として整理しています。能力を抽象的なベンチマークでなく、ツール利用や長いタスクの完遂として読むのが有益です。導入評価でも同じ仕事単位に分解すると比較しやすくなります。

### 2. [CLI-Anything が目指す Agent-Native な操作面](https://github.com/HKUDS/CLI-Anything)
`GitHub Trending · 開発ツール`

CLI-Anything はソフトウェアを agent から扱いやすい CLI に寄せる試みです。人間向け GUI があることと、自動化が安全に呼べることは別問題です。コマンドの冪等性、認可、失敗時の後始末まで確認して使うべきでしょう。

### 3. [Check Point 管理サーバーへの侵入活動](https://www.greynoise.io/blog/check-point-security-management-servers-intrusion-campaign)
`Hacker News · セキュリティ`

GreyNoise は Check Point のセキュリティ管理サーバーを狙う活動を報告しました。管理プレーンは利用者が少ないぶん監視が薄く、高い権限を持ちがちです。公開状況の確認、管理経路の制限、パッチ適用を優先してください。

### 4. [Claude Code のコントロールプレーンをどう作るか](https://www.v2ex.com/t/1259417)
`V2EX · AI開発ツール`

複数の Claude Code セッションをどう見渡すかというコミュニティの話題です。並列実行で必要なのはウィンドウ数ではなく、担当、ログ、停止操作を一か所で把握できることです。小さなダッシュボードでも監査可能性が上がります。

### 5. [Gemini AI Pro の契約可否をめぐる報告](https://www.v2ex.com/t/1259372)
`V2EX · 開発者コミュニティ`

Gemini AI Pro を契約できないという報告は、地域と決済が開発環境の可用性を左右する例です。特定の有料モデルを標準ツールにするなら、代替モデル、アカウント管理、引き継ぎ手順も決めておきます。調達も SRE 的に扱う価値があります。

### 6. [Lean 4 で Rust OSS を形式検証し、バグを見つけた記録](https://zenn.dev/koukyosyumei/articles/31c8fcf4da45b7)
`Zenn · 形式検証`

Lean 4 を使って Rust の OSS を検証し、多数の不具合を発見した実践記事です。形式検証は特殊な領域だけのものではなく、並行性や不変条件のようにテストで抜けやすい箇所で効きます。まずは境界の明確な小さなコアから試すのが現実的です。

### 7. [ExtendDB 1.0、ローカルで DynamoDB 互換環境を構築](https://www.publickey1.jp/blog/26/awsdynamodbextenddb10.html)
`Publickey · データベース`

ExtendDB 1.0 はローカルで DynamoDB 互換のデータベースを動かせるようにします。開発と CI のフィードバックを速くできますが、本番の制限値やインデックス、一貫性まで同一とは限りません。本番相当の検証を置き換えない前提で使いたい選択肢です。

### 8. [Superpowers で agent の作業手順を共有する](https://github.com/obra/superpowers)
`GitHub Trending · Agent開発`

Superpowers は coding agent 向けに再利用可能な作業手順をまとめるプロジェクトです。レビュー、テスト、検証の順序を「個人の習慣」からチームの資産へ移せます。外部スキルは便利でも、実行権限とネットワークアクセスを先にレビューしましょう。

### 9. [jQuery 4.1 正式版と 3.8](https://www.publickey1.jp/blog/26/jquery_41queryselectoralljquery_3xjquery_38.html)
`Publickey · Web技術`

jQuery 4.1 が正式版となり、3.x 系の最終版 3.8 も同時に出ました。レガシーな画面を抱える組織には、移行を急ぐよりブラウザ要件とプラグイン依存を棚卸しする契機になります。実ページの回帰試験を先に置くのが安全です。

### 10. [自己改善する Agent Harness の設計](https://zenn.dev/nttdata_tech/articles/9562962cc181a1)
`Zenn · Agent開発`

Claude Code と Codex を組み合わせた自律改善ハーネスの考え方を扱っています。自動で改善する仕組みほど、入力、合格条件、ロールバックを一周ごとに明示する必要があります。動き続けることと、安全にリリースできることは別です。

## 編集後記

本日の軸は、agent を便利な会話相手から管理可能な工程へ移すことです。まず確認したいのは Check Point の侵入活動、深掘りしたいのは Lean 4 の実践です。Anthropic News は取得できましたが、直近24時間で確認できる技術発表がなかったため、無理に採用しませんでした。
