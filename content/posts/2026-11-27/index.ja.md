---
title: "11月27日 · 今日のテック厳選10本"
date: 2026-11-27T07:00:00+09:00
draft: false
tags: ["digest", "2026-11", "ai", "developer-tools", "infrastructure"]
categories: ["daily"]
summary: "Agent の実行手順、ローカルデータ基盤、利用ポリシーを運用設計として読む一日です。"
---

# 11月27日 · 今日のテック厳選10本

## 本日のサマリー

今日はモデルの性能比較よりも、Agent を実務に置くための周辺設計が目立ちます。ツールの使い方、データの移送、ブラウザ権限、利用ポリシーは別々の話に見えて、いずれも「誰が何を実行し、あとで説明できるか」という問題です。

## 1. sqlite3_rsync で SQLite をリモートコピーする

**[Simon Willison / EN]** [記事を読む](https://simonwillison.net/2026/Nov/26/sqlite3-rsync/)

sqlite3_rsync は SQLite のファイルを遠隔地へ扱いやすくコピーするための道具です。単一ファイルという性質は、バックアップやエッジ配備で今も強みになります。導入時は正常系だけでなく、回線断・競合・再開まで試験しておきたいです。

## 2. Intel One Mono を開発環境の候補にする

**[Hacker News / EN]** [プロジェクトを見る](https://github.com/intel/intel-one-mono)

Intel One Mono への関心が再び集まっています。フォントは小さな選択ですが、記号の見分けや長いログの読みやすさに影響します。オープンソースなので、社内標準として配る際のライセンス確認も比較的簡潔です。

## 3. Superpowers が coding agent の手順を共有資産にする

**[GitHub Trending / EN]** [リポジトリを見る](https://github.com/obra/superpowers)

Superpowers は調査、実装、テスト、確認といった手順を Agent 用に再利用可能な形へまとめます。成果を安定させるには、モデル名より作業順序の方が効く局面があります。既存の CI、承認フロー、最小権限とどうつなぐかを先に決めるべきでしょう。

## 4. AI で書かれた MySQL 互換データベース MyDB の試み

**[V2EX / ZH]** [議論を見る](https://www.v2ex.com/t/1259897)

投稿者は AI coding で作った MyDB を紹介し、MySQL 互換と性能向上を掲げています。評価では速度の主張だけでなく、トランザクション、永続化、障害時の復旧、対応 SQL を確認する必要があります。試作品を作る速度が上がるほど、検証の設計が重要になります。

## 5. Antigravity 向け macOS ブラウザプラグインの組み合わせ

**[V2EX / ZH]** [議論を見る](https://www.v2ex.com/t/1260183)

この話題は、バックグラウンドブラウザとルーティングを Antigravity 用にまとめたものです。ブラウザ操作を Agent に渡す仕組みは便利な一方、認証済みページの文脈にも触れます。業務端末へ入れる前に、権限、通信先、ログの扱いを見ておきましょう。

## 6. Skills over MCP がツールの使い方までプロトコルに載せる

**[Publickey / JA]** [記事を読む](https://www.publickey1.jp/blog/26/mcpskills_over_mcpmcp.html)

Skills over MCP は、ツール接続だけでなく適切な利用手順も配布する方向性です。クライアントごとの説明文を減らせる可能性があります。一方で skill 定義は依存関係そのものなので、内容、版、実行権限をソフトウェア部品と同じように管理したいです。

## 7. ExtendDB 1.0 で DynamoDB 互換環境をローカルに置く

**[Publickey / JA]** [記事を読む](https://www.publickey1.jp/blog/26/awsdynamodbextenddb10.html)

ExtendDB 1.0 は DynamoDB 互換のデータベースをローカルで動かす選択肢です。開発と CI のフィードバックを速くできますが、本番の制限値や整合性まで同じとは限りません。ローカルの快適さと本番相当テストを分けておくのが安全です。

## 8. Anthropic が利用ポリシーを更新

**[Anthropic News / EN]** [更新を読む](https://www.anthropic.com/news/2026-usage-policy-update)

利用ポリシーの改定は、モデルを組み込むサービスでは実装要件の変化でもあります。入力の分類、禁止領域への対応、監査可能な記録が今の運用と合っているか確認しましょう。日本企業の導入でも、法務だけに渡さずプロダクトの例外処理へ落とす必要があります。

## 9. AI for Science を研究機関へ広げる取り組み

**[Anthropic News / EN]** [発表を読む](https://www.anthropic.com/news/ai-for-science-expands-foundations-research-institutions)

Anthropic は AI for Science の対象を財団や研究機関へ広げると発表しました。仮説づくりを加速しても、研究の価値はデータ来歴と再現可能性で決まります。開発側はモデルの出力だけでなく、検証結果を残せるワークフローを整えたいところです。

## 10. Agent Skills を Agentic AI Foundation へ寄贈

**[Anthropic News / EN]** [発表を読む](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation)

Agent Skills の寄贈は、実行手順を実装間で持ち運ぶための標準化を後押しします。相互運用性が上がっても、外部から入る skill を無条件に信頼してはいけません。由来、権限、段階的なロールアウトを運用の一部にしましょう。

## 編集後記

今日のテーマは、Agent を便利なデモから説明可能な業務工程へ移すことです。まずは sqlite3_rsync の具体的な設計を読み、次に Skills over MCP の依存関係としての側面を確認するのがおすすめです。Zenn は取得できましたが、当日のトップはイベント・告知中心で、技術記事として十分に検証できる項目を選べなかったため見送りました。
