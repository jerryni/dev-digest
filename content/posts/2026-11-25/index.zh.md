---
title: "11月25日 · 今日技术精选 10 条"
date: 2026-11-25T07:00:00+09:00
draft: false
tags: ["digest", "2026-11", "ai", "security", "devtools"]
categories: ["daily"]
summary: "今天的线索集中在可控的智能体工作流、供应链安全与本地可复现的开发基础设施。"
---

## 今日速览

今天不是又一轮模型参数比较，而是工程化细节开始浮出水面：如何让智能体可观测、如何给管理面补洞、以及怎样把云端依赖搬回可验证的本地环境。中文社区对订阅可得性和控制面的讨论，也提醒跨区域团队别把付款、账号和权限当成产品之外的事。

### 1. [三次 LLM 能力拐点](https://simonwillison.net/2026/Nov/24/llm-inflection-points/)
`Simon Willison · AI 工程`

Simon Willison 复盘过去十二个月里 LLM 与 coding agent 的三次能力跃迁。值得读的不是结论本身，而是他把能力变化放回具体工作流：工具调用、长任务和交付责任。团队评估 agent 时，也该按这些任务切片，而非只看单次 demo。

### 2. [CLI-Anything：让桌面软件更适合 Agent 操作](https://github.com/HKUDS/CLI-Anything)
`GitHub Trending · 开发者工具`

CLI-Anything 试图为各类软件补齐面向 agent 的命令行入口。它反映了一个朴素趋势：GUI 能给人看，不等于能被自动化稳定调用。引入前要核对命令的幂等性、权限边界和失败后的恢复路径。

### 3. [Check Point 管理服务器遭遇主动入侵活动](https://www.greynoise.io/blog/check-point-security-management-servers-intrusion-campaign)
`Hacker News · 安全`

GreyNoise 报告称 Check Point 安全管理服务器正被主动攻击。管理平面通常比业务入口更容易被忽略，却握着更高权限；优先盘点暴露面、限制管理访问并按厂商建议修补。安全设备不是天然安全区。

### 4. [Claude Code 的最佳控制面讨论](https://www.v2ex.com/t/1259417)
`V2EX · AI 开发工具`

V2EX 用户讨论怎样给 Claude Code 配一个更顺手的控制面。多 agent 并发时，关键并不是多开几个终端，而是任务归属、日志和中断机制有没有统一出口。把运行状态做成可审计的信息面板，往往比再加一层提示词更值。

### 5. [Gemini AI Pro 订阅开通受限](https://www.v2ex.com/t/1259372)
`V2EX · 开发者社区`

关于 Gemini AI Pro 无法开通的反馈，折射出开发工具全球化后的现实摩擦：区域、支付和账号策略都可能中断工作流。依赖付费模型的团队需要明确备用账号、替代模型和权限交接。可用性也包括采购可用性。

### 6. [用 Lean 4 形式验证 Rust OSS，找到了大量缺陷](https://zenn.dev/koukyosyumei/articles/31c8fcf4da45b7)
`Zenn · 形式验证`

这篇 Zenn 文章记录了用 Lean 4 验证 Rust 开源项目并发现缺陷的过程。形式化不必等到安全关键系统才有价值；它特别适合把并发、不变量和边界条件从“经验”变成可检查的契约。先从最难写单测的核心模块试起更实际。

### 7. [ExtendDB 1.0：可在本机构建 DynamoDB 兼容数据库](https://www.publickey1.jp/blog/26/awsdynamodbextenddb10.html)
`Publickey · 数据库`

Publickey 报道 ExtendDB 1.0，可在 Windows、Linux 与 macOS 上运行 DynamoDB 兼容数据库。对本地开发和 CI 来说，兼容层能降低联调成本，但不能替代对真实云服务限额、索引和一致性语义的验证。把它当快速反馈环境，而不是生产等价物。

### 8. [Superpowers：把可复用工作流装进 Coding Agent](https://github.com/obra/superpowers)
`GitHub Trending · Agent 工程`

Superpowers 把常见的工程步骤组织为可复用的 agent 技能。它的价值在于让团队把“先测试、再改动、最后验证”固化成流程，而不是每次重新口头约定。安装第三方技能前仍应审查其工具权限和网络行为。

### 9. [jQuery 4.1 正式版发布](https://www.publickey1.jp/blog/26/jquery_41queryselectoralljquery_3xjquery_38.html)
`Publickey · Web 平台`

jQuery 4.1 正式发布，内部实现进一步统一到 querySelectorAll，同时 3.8 作为 3.x 的最后版本一同推出。遗留项目不必为升级而升级，但这是清点浏览器兼容目标与旧插件依赖的好时机。先在真实页面和埋点链路上做回归。

### 10. [自律改善 Harness：用 Claude Code 与 Codex 组织 Agent](https://zenn.dev/nttdata_tech/articles/9562962cc181a1)
`Zenn · Agent 工程`

文章讨论如何让 Claude Code 与 Codex 组成会持续改进的工作 harness。自动改进最容易越过“有帮助”和“不可控”的边界，因此每一轮都需要明确输入、验收标准和回滚点。能自己跑，不代表可以自己上线。

## 编者按

今天的主题是把 agent 从聊天窗口搬进受约束的工程系统：控制面、技能、测试和权限缺一不可。优先读 Check Point 的入侵通报与 Lean 4 实践；前者关乎当下暴露面，后者关乎如何把正确性前移。Anthropic News 可访问，但没有过去 24 小时内可确认的新技术公告，因此未强行纳入。
