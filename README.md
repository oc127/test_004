# Edge Protocol

> AI-powered Decision Intelligence for Prediction Markets and Beyond.

从 Polymarket 工具切入，目标是 3 年内进化为**信息聚合协议层**：把分散的信息
（新闻、链上数据、社交媒体、市场行情）针对用户的具体决策场景，用 AI 实时
聚合 + 判断 + 输出可执行建议。

## 当前状态

仓库目前处于**架构设计阶段**。代码尚未开始实现。

- 📐 **设计文档（唯一权威）**：[`docs/architecture.md`](docs/architecture.md) — 系统架构设计 v0.1

> ⚠️ 设计文档 §11.3 末尾及 §11.4 由原始草稿截断后**推断补全**，文档内已明确标注。
> 待补充原始内容后请覆盖标注区块。

## 七层架构一览

| Layer | 名称 | 职责 |
|-------|------|------|
| 7 | Distribution | Web / Mobile / Telegram / API / Agent SDK |
| 6 | Application | Polymarket App（MVP），其余 Phase 2+ 预留 |
| 5 | Signal & Strategy | Signal Engine / Portfolio Monitor / Backtest |
| 4 | AI Inference | Probability Engine / News Correlation / Pattern Detect |
| 3 | Knowledge & Memory | Vector DB / Knowledge Graph / Signal History |
| 2 | Data Source | Market / News / Social / Onchain Adapters |
| 1 | Infrastructure | Storage / Compute / Auth / Payment / Wallet |

## 核心战略原则

1. **垂直起步，平台终局** — 今天做工具，每行代码按 3 年后做平台设计
2. **AI × Crypto 真交集** — Day 1 设计链上信誉、可代币化资产
3. **永远非托管** — 只读用户持仓，永不持有私钥
4. **Adapter 模式** — 所有数据源 / 市场 / 应用可插拔

详见 [`docs/architecture.md`](docs/architecture.md)。
