---
title: "12月4日 · 今日のテック厳選10本"
date: 2026-12-04T07:00:00+09:00
draft: false
tags: ["digest", "2026-12", "ai", "security", "developer-tools", "databases"]
categories: ["daily"]
summary: "オープンモデル、耐量子暗号、Agent運用をつなぐのは、変化を安全に扱うための設計です。"
---

# 12月4日 · 今日のテック厳選10本

## 本日のサマリー

モデルの選択肢は増え、Agent は手順を持つようになり、暗号の移行はネットワーク製品へ入り始めました。共通する論点は導入そのものではなく、評価、権限、切り戻しを含む運用設計です。便利なものほど、境界を先に決めておきたい日です。

## ピックアップ

### 1. [Prelude 9B：欧州言語を意識したオープンモデル](https://openeurollm.eu/blog/prelude-announcement) · Hacker News

Prelude 9B はオープンウェイトと欧州言語への対応を打ち出しています。導入判断ではベンチマークだけでなく、ライセンス、配置場所、評価を誰が維持するかまで見る必要があります。小さめのモデルでも、検証可能な運用境界を作れるなら十分に戦力になります。

### 2. [Superpowers：コーディングAgent向けスキルと開発手法](https://github.com/obra/superpowers) · GitHub Trending

Superpowers は、コーディング Agent の作業手順を再利用可能なスキルとして配布する試みです。重要なのはプロンプトの巧拙より、手順を版管理し、レビューし、再現できることです。導入時は実行可能な社内手順書として扱い、権限と人による介入点を確認したいところです。

### 3. [Datasetteでテーブル作成とデータ入力を行う](https://simonwillison.net/2026/Dec/3/creating-tables-and-data-entry/) · Simon Willison

Datasette Advent の新しい記事は、閲覧・検索中心だったツールに構造化データの入力を加えます。社内の小さなデータツールは、編集できるようになった瞬間からワークフローになります。入力検証、変更履歴、権限設計を後回しにしないことが、長く使える差になります。

### 4. [QuireKitが20年前の .doc をサポート](https://www.v2ex.com/t/1262036) · V2EX

ブラウザと Node で利用できる QuireKit が、古い `.doc` を扱えるようにしたという話です。現場では、受け取るファイル形式を開発側が選べないことが少なくありません。対応可否だけでなく、どこまで再現するか、壊れた文書をどう扱うかを契約として明示するのが実務的です。

### 5. [自動NAT越えを備えたリモート接続の代替案](https://www.v2ex.com/t/1261769) · V2EX

自動ホールパンチを行えるリモートツールを探す投稿です。接続できるかどうかは始まりにすぎず、ID連携、中継時の挙動、監査ログ、端末の失効も比較対象になります。開発環境への遠隔アクセスでは、利便性と最小権限を同時に設計する必要があります。

### 6. [AWSがPostgreSQLのデータベースブランチ機能をプレビュー](https://www.publickey1.jp/blog/26/awspostgresql.html) · Publickey

AWS が PostgreSQL のコピーを作りやすくするデータベースブランチ機能をプレビューしました。検証や障害解析の速度は上がりますが、機微データの複製やスキーマ差分の管理は難しくなります。使い捨て環境を増やすなら、マスキングと期限切れ削除を標準にしたいです。

### 7. [AWSが分析系サービスでDuckDB SQLを共通言語に](https://www.publickey1.jp/blog/26/awsduckdb_sqlamazon_athenaamazon_emramazon_redshift.html) · Publickey

Athena、EMR、Redshift で DuckDB SQL を共通化するという発表です。SQL の見た目がそろっても、関数、実行計画、コストまで同じとは限りません。移行を急ぐ前に、代表クエリの互換性と料金を継続確認するテストセットを持つと安心です。

### 8. [Tailscale v1.106の耐量子鍵交換](https://tailscale.com/blog/pqc-key-exchange) · Tailscale

Tailscale v1.106 は耐量子鍵交換をネットワーク製品の更新として届けています。ハイブリッド移行なら、既存方式をすぐ捨てずに保護を追加できます。まず必要なのは、どのクライアントや中継機がポリシー適用前に更新を必要とするかの棚卸しです。

### 9. [Cloudflareが2027年の全面耐量子化を掲げる](https://blog.cloudflare.com/project-quantum-leap/) · Cloudflare

Cloudflare の目標は2027年の全面的な耐量子対応です。難しいのは暗号方式を一つ選ぶことではなく、ブラウザ、証明書、オリジン、監視を同じ移行計画に乗せることです。ロードマップには目標日だけでなく、依存関係、段階導入の指標、戻し方まで必要です。

### 10. [AnthropicがClaude Fable 5.2とMythos 5.2を発表](https://www.anthropic.com/claude-fable-and-mythos-5-2) · Anthropic

新モデルの公開は、利用可能であることと本番投入できることが別だと改めて示します。代表的な業務での評価、費用の上限、安全策、切り戻しを用意した上で試すのがよいでしょう。速く試しても運用の前提を静かに変えない、その姿勢が重要です。

## 編集後記

今日は、能力の追加よりも安全な受け皿に注目したい一日でした。ネットワークを担当するなら Tailscale と Cloudflare を続けて、社内データツールを作るなら Datasette を先に読むのがおすすめです。設定済みの全ソースには到達でき、Anthropic はニュースページで最新として表示されていた発表を採用しました。
