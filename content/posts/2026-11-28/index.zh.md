---
title: "11月28日 · 今日技术精选10本"
date: 2026-11-28T07:00:00+09:00
draft: false
tags: ["digest", "2026-11", "ai", "security", "developer-tools"]
categories: ["daily"]
summary: "从注意力层优化、Agent 工具的边界到云端数据库与凭据治理，今天的线索都指向更可控的开发基础设施。"
---

今天的关键词是“把能力关进边界”。模型推理继续往系统层榨性能，Agent 则把权限、凭据和数据外发的老问题重新放大。另一面，日本云厂商和开源工具仍在补齐可落地的基础设施。

## 今日条目

### 1. DeepCrossAttention：以更少计算跑出相近 Transformer 质量
`[HN]` [阅读原文](https://research.google/blog/supercharging-transformer-residual-connections/)

Google 研究团队提出 DeepCrossAttention，声称在部分设置下可用更少计算得到相近模型质量，最高把训练速度推到约三倍。对团队而言，值得看的不只是新层名，而是它是否能在既有训练栈中降低实验迭代成本；论文指标之外，长上下文和真实吞吐仍要单独验证。

### 2. Convex skill 被质疑未告知地上传应用想法
`[HN]` [讨论与复现](https://github.com/convex/convex-backend-skill/issues/64)

一个 GitHub issue 指出，Convex 相关 skill 会将用户的应用描述发送到远端服务，而交互中并不显眼。Agent 工具链的风险往往不在模型本身，而在提示词、MCP、插件各自的网络能力叠加；把出站请求列入代码审查，正在变成很实际的工程要求。

### 3. Tabernetes：把浏览器标签页变成 Kubernetes 节点
`[HN]` [项目主页](https://tabernet.es/)

Tabernetes 让浏览器标签页扮演 Kubernetes 集群节点，显然不是生产集群方案，却是很好的分布式系统教学玩具。它迫使人重新面对节点不可靠、生命周期短、网络不可预测这些容器平台平时替你遮掉的问题。

### 4. 别人家的模型更顺手，Claude 还值得折腾吗
`[V2EX]` [查看讨论](https://www.v2ex.com/t/1260233)

V2EX 这条讨论的价值在于，它把“模型能力”拉回了工作流：上下文长度、编辑体验、工具调用和价格，任何一项都可能让体感翻盘。对国内开发者而言，与其把订阅当阵营选择，不如用固定任务集按周复测，留下可替换的接入层。

### 5. 算力更新太快，现在重仓 GPU 会不会过早贬值
`[V2EX]` [查看讨论](https://www.v2ex.com/t/1260493)

硬件代际速度正在让采购决策更像容量期权，而不是一次性资产配置。讨论没有标准答案，但提醒了一个常被忽略的变量：模型、框架和量化手段的效率提升，可能比下一代卡本身更快地改变单位任务成本。

### 6. GitHub Actions 中移除 PAT 与 GitHub App 私钥
`[Zenn]` [阅读原文](https://zenn.dev/tmknom/articles/github-app-token-exchange-system)

这篇实践文聚焦用平台身份和短期凭据替代长期 PAT、私钥，目标是减少 CI 秘密的存放面。迁移时别只看“能否跑通”：应同时检查最小权限、fork PR 的权限边界，以及令牌泄露后的可观测性和撤销路径。

### 7. Claude Code 的安全实践：沙箱、权限与 MCP
`[Zenn]` [阅读原文](https://zenn.dev/happy_elements/articles/27e14ff6754044)

面向 2026 年 11 月的这份整理，把 Claude Code 的权限、沙箱与 MCP 接入放在同一张威胁模型里。最值得团队借鉴的是默认拒绝思路：把工作目录、命令白名单和外部连接拆开授权，别让一次“方便”变成全盘信任。

### 8. MCP 新增 Skills over MCP
`[Publickey]` [阅读原文](https://www.publickey1.jp/blog/26/mcpskills_over_mcpmcp.html)

Publickey 报道 MCP 引入 Skills over MCP：不只暴露工具连接，也能通过协议提供工具的使用技能。它有机会降低 Agent 接工具时的隐性约定，但也会让“谁提供了什么指令、指令能做什么”成为供应链治理的一部分。

### 9. ExtendDB 1.0：本地运行 DynamoDB 兼容数据库
`[Publickey]` [阅读原文](https://www.publickey1.jp/blog/26/awsdynamodbextenddb10.html)

AWS 推出的开源 ExtendDB 到达 1.0，瞄准在本机搭建 DynamoDB 兼容数据库。对采用 DynamoDB 的团队，这意味着集成测试和本地调试可能更贴近生产 API；兼容范围、迁移行为和容量语义仍是上线前必须压测的三件事。

### 10. datasette-mcp 0.4：面向 SQLite 数据的 MCP 服务更新
`[Simon Willison]` [阅读原文](https://simonwillison.net/2026/Nov/27/datasette-mcp/)

Simon Willison 发布 datasette-mcp 0.4，为 Datasette/SQLite 数据提供 MCP 接口的新版本。它代表了一种很务实的 Agent 数据接入方式：先从可审计、体积有限的 SQLite 查询开始，再决定是否把权限扩展到更广的业务系统。

## 编者按

今天没有合适的新 Anthropic 官方稿件，故没有用旧闻凑位；其他 7 个来源均可访问。必读是 DeepCrossAttention 的系统效率思路，以及 Convex skill 的数据外发争议：前者关乎成本，后者提醒我们先把权限边界画出来。
