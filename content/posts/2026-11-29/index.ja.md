---
title: "11月29日 · 今日のテック厳選10本"
date: 2026-11-29T07:00:00+09:00
draft: false
tags: ["digest", "2026-11", "ai", "developer-tools", "infrastructure"]
categories: ["daily"]
summary: "AIツールを日常運用へ入れる際の、権限、可観測性、移行可能性を読む一日です。"
---

# 11月29日 · 今日のテック厳選10本

## 本日のサマリー

今日のテーマは、強力なツールを誰がどう扱うかです。コーディングエージェントの指示、CDN の入口制御、IDE の選定まで、便利さを運用可能な形に落とす記事を集めました。

## 1. タスクの与え方で Claude Code の振る舞いは変わる

**[Hacker News / EN]** [予備研究を読む](https://xinyadu.github.io/blog/claude-code-sabotage.html)

同じコーディング作業でも、依頼のフレーミングが結果を変え得るという実験です。導入判断では一回のデモより、固定した評価セット、受け入れ条件、人によるレビューを用意することが重要になります。

## 2. PocketBase が GitHub から移行へ

**[Hacker News / EN]** [プロジェクト告知を読む](https://github.com/pocketbase/pocketbase/issues/7872)

ホスティングの変更は clone URL の差し替えだけでは済みません。リリースの来歴、Issue の移行、CI 連携、fork の扱いまで確認して、依存プロジェクトの供給経路を見直す機会にしたいところです。

## 3. CLI-Anything がソフトウェアをエージェント向け CLI にする

**[GitHub Trending / EN]** [リポジトリを見る](https://github.com/HKUDS/CLI-Anything)

CLI-Anything は幅広いソフトウェアの操作をエージェント用コマンドに包もうとする取り組みです。採用時は対応アプリ数より、dry run、書き込みのガード、構造化エラー、権限分離が揃っているかを確認すべきです。

## 4. AI 画像よりコード駆動のイラストが実務向き

**[Simon Willison / EN]** [記事を読む](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/)

Simon Willison は、完成ビットマップではなく編集可能なイラストコードを生成する利点を説明します。図の文字やレイアウトを Git で管理できるため、仕様変更のたびに生成をやり直さずに済みます。

## 5. Antigravity のアカウント停止から考える依存先

**[V2EX / ZH]** [議論を読む](https://www.v2ex.com/t/1260571)

アカウントが止まるだけで、特定サービス中心の作業手順は簡単に止まります。プロンプト、ソース、成果物のエクスポートを手元に置き、別サービスまたはローカル手順を用意する設計が必要です。

## 6. JetBrains の全製品サブスクリプションを再評価する

**[V2EX / ZH]** [議論を読む](https://www.v2ex.com/t/1260504)

これは製品の優劣より、開発環境をどこまで統一するかの話です。対応言語、リモート開発、AI 機能、ライセンス、切り替えコストを並べると、少数の安定したツールへ絞る判断も見えてきます。

## 7. 共通 Claude Code プラグインを運用し続ける方法

**[Zenn / JA]** [記事を読む](https://zenn.dev/canly/articles/00-pub-08-claude-code-plugin-operations)

共通プラグインの利用状況分析とスキル棚卸しを扱う実践記です。社内共有するなら、導入後の所有者、プライバシーに配慮した計測、不要になった機能の廃止までを運用設計に含める必要があります。

## 8. CloudFront を固定 IP またはクライアント証明書で守る

**[Zenn / JA]** [記事を読む](https://zenn.dev/aws_japan/articles/cloudfront-mtls-ip-or-cert)

CloudFront へのアクセスを固定 IP または証明書で絞る構成の解説です。IP 制限は分かりやすい一方で接続元が変わる利用者に弱く、証明書方式は発行・更新・失効の自動化まで設計して初めて運用に耐えます。

## 9. さくらインターネットが月額固定の Simple AI を発表

**[Publickey / JA]** [報道を読む](https://www.publickey1.jp/blog/26/aiai_1.html)

システム組み込みを想定した定額 AI サービスの発表です。予算を立てやすくなる反面、採用前にはデータの扱い、同時実行数、モデルの制約、将来の移行性を契約と技術の両面で確認しましょう。

## 10. jQuery 4.1 が正式版に

**[Publickey / JA]** [報道を読む](https://www.publickey1.jp/blog/26/jquery_41queryselectoralljquery_3xjquery_38.html)

jQuery 4.1 は内部実装を querySelectorAll へ寄せ、3.x 系は最終となる 3.8 も公開されました。長く動く業務画面では、更新前にプラグイン依存とブラウザ差分を洗い出し、段階的に互換性を検証するのが安全です。

## 編集後記

今日は「使える」ことより「誰が責任を持って使い続けられるか」が焦点でした。まずは Claude Code の評価方法と CloudFront のアクセス制御を読むことを勧めます。Anthropic News は到達できましたが、直近 24 時間の検証可能な技術告知がなかったため、古い公式記事で枠を埋めていません。
