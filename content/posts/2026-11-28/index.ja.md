---
title: "11月28日 · 今日のテック厳選10本"
date: 2026-11-28T07:00:00+09:00
draft: false
tags: ["digest", "2026-11", "ai", "security", "developer-tools"]
categories: ["daily"]
summary: "モデル効率、Agent の権限設計、クラウド互換データベースを中心に、開発基盤を制御可能にする話題を追います。"
---

今日は、性能を伸ばす話と、能力をどこまで許可するかという話が並びました。AI を開発フローへ入れるほど、速度だけでなく資格情報、外部通信、ローカルデータの扱いを設計対象にする必要があります。日本のクラウド基盤と実装記事も、実務の足場として押さえておきたいところです。

## 今日のピックアップ

### 1. DeepCrossAttention で Transformer の計算を圧縮する
`[HN]` [原文](https://research.google/blog/supercharging-transformer-residual-connections/)

Google の DeepCrossAttention は、条件によって近い品質をより少ない計算で得られ、最大約3倍の高速化をうたいます。日本企業での検証では、ベンチマークの数字だけで判断せず、長文入力、バッチサイズ、既存の分散学習基盤まで含めて費用対効果を測るべきです。

### 2. Convex の skill にアプリ案の外部送信を懸念する報告
`[HN]` [Issue を読む](https://github.com/convex/convex-backend-skill/issues/64)

GitHub Issue では、Convex 関連 skill が利用者のアプリ案を明示性の低い形でリモートへ送るという指摘が出ています。Agent 導入ではコード生成の精度より先に、プロンプト、拡張、MCP が持つ通信先を棚卸しすることが重要です。

### 3. ブラウザタブを Kubernetes ノードにする Tabernetes
`[HN]` [プロジェクト](https://tabernet.es/)

Tabernetes はブラウザのタブを Kubernetes のノードとして扱う実験です。本番用途向けではありませんが、ノードの離脱、短命なプロセス、予測不能なネットワークを手触りで学べるため、分散システムの教材として面白い試みです。

### 4. 他モデルが使いやすいなら Claude を使い続ける理由はあるか
`[V2EX]` [議論を見る](https://www.v2ex.com/t/1260233)

この議論は、モデル比較をベンチマークから日々の操作感へ戻してくれます。日本の開発組織でも、IDE 連携、編集の安定性、料金、チームの知識共有を含む固定タスクで評価し、特定ベンダーに作業手順を固定しないのが安全です。

### 5. GPU への投資は世代交代で早く陳腐化するのか
`[V2EX]` [議論を見る](https://www.v2ex.com/t/1260493)

GPU の更新速度が速い今、設備投資は単純な調達ではなく柔軟性を買う判断になっています。次世代ハードだけでなく、量子化、推論ランタイム、モデル設計が単位コストをどれだけ変えるかも、オンプレミスとクラウドの比較に入れたいところです。

### 6. GitHub Actions から PAT と App 秘密鍵を減らす
`[Zenn]` [原文](https://zenn.dev/tmknom/articles/github-app-token-exchange-system)

長期 PAT や GitHub App の秘密鍵を、プラットフォームの ID と短期資格情報で置き換える実践です。導入時は、最小権限だけでなく fork からの PR、失効手順、監査ログまで運用設計に含めると後戻りが減ります。

### 7. Claude Code のサンドボックスと MCP を安全に扱う
`[Zenn]` [原文](https://zenn.dev/happy_elements/articles/27e14ff6754044)

Claude Code の権限、サンドボックス、MCP 接続を一つの脅威モデルとして整理した記事です。便利さを優先して全権限を与えるのではなく、作業ディレクトリ、実行コマンド、ネットワークを別々に許可する設計が参考になります。

### 8. MCP に Skills over MCP が加わる
`[Publickey]` [原文](https://www.publickey1.jp/blog/26/mcpskills_over_mcpmcp.html)

MCP が接続先のツールだけでなく、使い方のスキルもプロトコル経由で提供できるようになったという報道です。導入側は利便性を得る一方、配布された指示が何を誘導し、どの権限を要求するのかをレビューする仕組みが必要になります。

### 9. DynamoDB 互換のローカルデータベース ExtendDB 1.0
`[Publickey]` [原文](https://www.publickey1.jp/blog/26/awsdynamodbextenddb10.html)

AWS のオープンソース ExtendDB が 1.0 に到達し、ローカルで DynamoDB 互換のデータベースを構築できます。結合テストや開発時の再現性には朗報ですが、互換性の範囲、性能、障害時の振る舞いは実サービスの前に確認しましょう。

### 10. datasette-mcp 0.4 が SQLite を Agent に近づける
`[Simon Willison]` [原文](https://simonwillison.net/2026/Nov/27/datasette-mcp/)

datasette-mcp 0.4 は Datasette と SQLite のデータを MCP で扱うための更新です。いきなり社内の広いデータへ接続する前に、監査しやすい SQLite からクエリ権限とログの運用を固める、という段階的な導入に向いています。

## 編集後記

Anthropic のニュースページには過去24時間で収録に適した新規記事が見当たらず、無理に旧記事は入れませんでした。今日の必読は DeepCrossAttention と、skill の外部通信を問う Convex の Issue です。速さと便利さを採用するほど、境界を仕様に落とす仕事が増えています。
