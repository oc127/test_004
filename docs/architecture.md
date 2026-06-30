# Edge Protocol — 系统架构设计 v0.1

> **项目代号**：Edge（最终命名待定）
> **定位**：AI-powered Decision Intelligence for Prediction Markets and Beyond
> **目标**：从 Polymarket 工具切入，3 年内进化为信息聚合协议层
> **文档版本**：v0.1
> **作者**：欧先生 × Claude
> **日期**：2026-06-30

---

## 0. 项目愿景与战略

### 0.1 一句话定位

> 把分散在各处的信息（新闻、链上数据、社交媒体、市场行情），针对用户的某个具体决策场景，用 AI 实时聚合 + 判断 + 输出可执行建议。

### 0.2 商业目标

- **短期（12 个月）**：Polymarket 工具 MVP 跑通，1000 付费用户、MRR $10 万
- **中期（24 个月）**：扩展到多个 prediction market（Kalshi 等）+ 加密交易，MRR $30-50 万
- **长期（36 个月）**：从 SaaS 升级为信息聚合协议层，发币、形成飞轮
- **目标**：3-5 年内，创始人净到手 1 亿 RMB / 年

### 0.3 进化路径

```
Phase 1 (0-12月): 垂直切入 Polymarket 工具
    → 验证 AI 信号有 alpha + 用户愿付费

Phase 2 (12-24月): 多场景扩展
    → 加 Kalshi、加密交易等数据源

Phase 3 (24-36月): SaaS → 协议
    → 发币、链上信誉系统、信号市场化

Phase 4 (36月+): 信息聚合基础设施
    → 任何人发布信号、任何人订阅
```

### 0.4 核心战略原则

1. **垂直起步，平台终局**：今天做 Polymarket 工具，但每行代码按 3 年后做平台的方向设计
2. **AI × Crypto 真交集**：不是 SaaS 套个 Web3 皮，从 Day 1 设计链上信誉、可代币化的资产沉淀
3. **永远非托管**：监管合规 + 信任 + 降低复杂度
4. **Adapter 模式**：所有数据源、所有市场、所有应用都可插拔

---

## 1. 架构总览

```
┌─────────────────────────────────────────────────────────┐
│  Layer 7: Distribution Layer（分发层）                  │
│  Web App / Mobile / Telegram Bot / API / Agent SDK      │
├─────────────────────────────────────────────────────────┤
│  Layer 6: Application Layer（应用层）                   │
│  Polymarket App │ Kalshi App* │ Crypto App* │ ...       │
├─────────────────────────────────────────────────────────┤
│  Layer 5: Signal & Strategy Layer（信号与策略层）       │
│  Signal Engine │ Portfolio Monitor │ Backtest Engine    │
├─────────────────────────────────────────────────────────┤
│  Layer 4: AI Inference Layer（AI 推理层）               │
│  Probability Engine │ News Correlation │ Pattern Detect │
├─────────────────────────────────────────────────────────┤
│  Layer 3: Knowledge & Memory Layer（知识与记忆层）      │
│  Vector DB │ Knowledge Graph │ Signal History           │
├─────────────────────────────────────────────────────────┤
│  Layer 2: Data Source Layer（数据源层）                 │
│  Market Adapters │ News Adapters │ Social Adapters      │
├─────────────────────────────────────────────────────────┤
│  Layer 1: Infrastructure Layer（基础设施层）            │
│  Storage │ Compute │ Auth │ Payment │ Wallet            │
└─────────────────────────────────────────────────────────┘

* 标记为 Phase 2+ 模块，地基阶段留接口不实现
```

---

## 2. Layer 1: Infrastructure Layer（基础设施层）

### 2.1 存储

| 类型 | 选型 | 用途 |
|------|------|------|
| 关系型数据库 | PostgreSQL (via Supabase) | 用户、订阅、订单、信号元数据 |
| 时序数据库 | TimescaleDB extension | 市场价格、AI 信号、事件流 |
| 对象存储 | Cloudflare R2 | 新闻 raw、截图、报告 |
| 缓存 | Redis (Upstash) | API 限速、热数据缓存、session |
| 向量数据库 | Qdrant (自托管) 或 Pinecone | 语义检索 |

**MVP 建议**：直接用 Supabase（PostgreSQL + Auth + Storage 一站式），后期再迁移。

### 2.2 计算

- **应用服务器**：Python 3.12 + FastAPI
- **任务队列**：Celery + Redis（处理后台 AI 推理任务）
- **定时任务**：APScheduler 或 Celery Beat
- **部署平台**：MVP 用 Railway（零运维），规模化后迁移 AWS/GCP

### 2.3 身份认证

- **用户登录**：Privy SDK（邮箱 + 钱包双登录）
- **API 鉴权**：JWT + API Key
- **管理后台**：独立鉴权

### 2.4 支付

- **法币订阅**：Stripe（覆盖 90% 用户）
- **加密支付**：Coinbase Commerce 或直接 USDC 接收
- **未来代币支付**：预留接口（Phase 3）

### 2.5 钱包接入

- **集成**：WalletConnect v2 + Privy Wallet SDK
- **核心原则**：**100% 非托管**，只读用户持仓，永不持有用户私钥
- **链支持优先级**：Polygon > Ethereum > Base > Solana

### 2.6 监控与日志

- **错误监控**：Sentry
- **日志聚合**：Logtail 或 Better Stack
- **APM**：MVP 阶段不需要，规模化后加 Datadog

### 2.7 选型原则

**MVP 阶段全用 SaaS / 托管服务，不自建任何基础设施**。所有自建都是规模化以后才做的事。

---

## 3. Layer 2: Data Source Layer（数据源层）

**这一层是未来扩展性的关键** —— 所有数据源都通过统一 Adapter 接入，新增数据源只需写新 Adapter。

### 3.1 统一 Adapter 接口

```python
from abc import ABC, abstractmethod
from datetime import datetime
from typing import Iterator, List

class DataAdapter(ABC):
    """所有数据源必须实现的统一接口"""

    @abstractmethod
    def fetch_realtime(self, query: Query) -> Iterator[Event]:
        """实时数据流"""
        pass

    @abstractmethod
    def fetch_historical(self, query: Query, range: TimeRange) -> List[Event]:
        """历史数据"""
        pass

    @abstractmethod
    def get_schema(self) -> AdapterSchema:
        """数据格式自描述"""
        pass

    @abstractmethod
    def health_check(self) -> bool:
        """健康检查"""
        pass

    @abstractmethod
    def get_metadata(self) -> AdapterMetadata:
        """返回 Adapter 元信息（名称、版本、支持的查询类型等）"""
        pass
```

### 3.2 统一 Event Schema

所有 Adapter 抓到的数据，归一化为统一 Event 格式：

```python
from pydantic import BaseModel
from typing import List, Optional
from datetime import datetime
from enum import Enum

class EventType(Enum):
    PRICE_UPDATE = "price_update"
    NEWS = "news"
    TWEET = "tweet"
    TRADE = "trade"
    MARKET_RESOLUTION = "market_resolution"
    ONCHAIN_TX = "onchain_tx"

class Entity(BaseModel):
    type: str  # "person" / "company" / "event" / "market"
    id: str
    name: str
    metadata: dict = {}

class Event(BaseModel):
    id: str                       # UUID
    source: str                   # "polymarket" / "twitter" / "news"
    source_id: str                # 原始 ID
    timestamp: datetime
    type: EventType
    entity_refs: List[Entity]     # 关联实体
    payload: dict                 # 原始数据
    embedding: Optional[List[float]] = None  # 向量化表示
    indexed_at: datetime
```

### 3.3 MVP 阶段 Adapter 实现

| Adapter | 数据 | 优先级 | 月成本 |
|---------|------|--------|--------|
| **PolymarketAdapter** | 市场、价格、订单簿、持仓 | P0 | 免费 |
| **TwitterAdapter** | 关键账号 + 关键词 | P0 | $100-500 |
| **NewsAdapter** | Reuters/Bloomberg/综合新闻 | P0 | $200-1000 |
| **OnchainAdapter** | Polygon 链上数据（鲸鱼追踪） | P0 | 免费（Alchemy） |

### 3.4 Phase 2+ 预留 Adapter

```python
# 留接口、先不实现
class KalshiAdapter(DataAdapter): ...
class DexAdapter(DataAdapter): ...  # Uniswap / Hyperliquid
class SportsDataAdapter(DataAdapter): ...
class EconomicDataAdapter(DataAdapter): ...  # FRED
class PoliticalDataAdapter(DataAdapter): ...
class StockMarketAdapter(DataAdapter): ...
```

### 3.5 Adapter 具体实现指南

**PolymarketAdapter**：
- 文档：https://docs.polymarket.com
- API endpoint：https://gamma-api.polymarket.com
- WebSocket 订阅价格变动
- 重要数据：markets, orders, trades, prices, positions

**TwitterAdapter**：
- 用 X API v2 Basic tier（$100/月）或 ScrapingBee 替代
- 监控关键账号列表（动态可配）
- 关键词流（动态可配）

**NewsAdapter**：
- 主要源：NewsAPI.org、GNews、RSS 聚合
- 高质量源：Bloomberg Terminal API（贵）或 Refinitiv

**OnchainAdapter**：
- Polygon 链上数据用 Alchemy / QuickNode
- 监控 Polymarket 合约的大额交易
- 鲸鱼地址追踪

### 3.6 数据流速率与限流

| Adapter | 写入速率（预估） | 限流策略 |
|---------|--------------|---------|
| Polymarket | 100-1000 events/min | 无 |
| Twitter | 50-500 tweets/min | API tier 限制 |
| News | 10-100 articles/min | 无 |
| Onchain | 10-100 tx/min | RPC 限制 |

---

## 4. Layer 3: Knowledge & Memory Layer（知识与记忆层）

**这一层是 3 年后最值钱的数据资产所在**。

### 4.1 向量数据库

- **选型**：MVP 用 Pinecone（托管）或 Supabase pgvector；规模化后迁移 Qdrant（自托管）
- **用途**：存储所有 Event 的语义向量，支持"找相似新闻"、"找相似历史市场"
- **规模预估**：MVP 日新增 10万-100万 向量，规模化后日均千万级

### 4.2 知识图谱

- **选型**：MVP 用 PostgreSQL 关系表替代；规模化后用 Neo4j
- **节点**：人物、公司、事件、市场、概念
- **关系**："特朗普 - 关联 - 美国大选 - 关联 - Polymarket 市场 X"
- **用途**：新闻提到实体时，自动关联到所有相关市场

简化版 Schema：

```sql
CREATE TABLE entities (
    id UUID PRIMARY KEY,
    type VARCHAR(50),  -- person / company / event / concept
    name VARCHAR(500),
    metadata JSONB,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE entity_relations (
    id UUID PRIMARY KEY,
    from_entity_id UUID REFERENCES entities(id),
    to_entity_id UUID REFERENCES entities(id),
    relation_type VARCHAR(50),
    strength FLOAT,  -- 关联强度
    metadata JSONB,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE entity_event_links (
    entity_id UUID REFERENCES entities(id),
    event_id UUID,
    relevance FLOAT,
    PRIMARY KEY (entity_id, event_id)
);
```

### 4.3 Signal History（最重要资产）

```python
class SignalRecord(BaseModel):
    id: str
    timestamp: datetime
    market_id: str
    market_source: str  # "polymarket" / "kalshi" / ...
    market_question: str
    market_price_at_signal: float

    # AI 输出
    ai_estimated_probability: float
    confidence: float
    reasoning: str            # AI 给出的理由
    evidence_refs: List[str]  # 引用的 Event id

    # Prompt 版本（可追溯）
    prompt_version: str
    model_used: str

    # 公开度
    user_visible: bool
    paywall_tier: str  # "free" / "pro" / "premium"

    # 事后回填（关键!）
    market_resolved_at: Optional[datetime] = None
    actual_outcome: Optional[bool] = None
    signal_pnl_simulated: Optional[float] = None  # 假设按建议下注的 PnL
    accuracy_verified: bool = False
```

**关键设计原则**：
- 每个 AI 信号永久存档，包括完整推理链
- 事后回填真实结果，自动计算准确率
- **公开 track record**：网站永久展示，3 年后这是最强信任锚
- 这份数据本身就是资产，即使公司死了也值钱

### 4.4 User Memory（用户行为记忆）

```sql
CREATE TABLE user_interests (
    user_id UUID,
    topic VARCHAR(200),
    weight FLOAT,
    updated_at TIMESTAMPTZ
);

CREATE TABLE user_signal_interactions (
    user_id UUID,
    signal_id UUID,
    action VARCHAR(50),  -- viewed / accepted / rejected / acted_on
    feedback_score INT,  -- 用户反馈
    created_at TIMESTAMPTZ
);

CREATE TABLE user_positions_snapshots (
    user_id UUID,
    market_id VARCHAR(200),
    position_size FLOAT,
    avg_entry_price FLOAT,
    snapshot_at TIMESTAMPTZ
);
```

---

## 5. Layer 4: AI Inference Layer（AI 推理层）

这是项目的"大脑"，也是产品差异化最强的地方。

### 5.1 多模型路由策略

```python
from enum import Enum

class TaskComplexity(Enum):
    DEEP_REASONING = "deep_reasoning"      # 深度推理（关键概率判断）
    FAST_CLASSIFICATION = "fast"           # 快速分类（新闻打标）
    LONG_CONTEXT = "long_context"          # 超长上下文（多源融合）
    EMBEDDING = "embedding"                # 向量化

class ModelRouter:
    """根据任务复杂度路由到不同模型"""

    MODEL_MAP = {
        TaskComplexity.DEEP_REASONING: "claude-opus-4-7",
        TaskComplexity.FAST_CLASSIFICATION: "gpt-5-mini",
        TaskComplexity.LONG_CONTEXT: "gemini-2-pro",
        TaskComplexity.EMBEDDING: "text-embedding-3-large",
    }

    def route(self, task: AITask) -> str:
        return self.MODEL_MAP[task.complexity]
```

### 5.2 核心推理模块

#### Module A: Probability Engine（概率引擎）— 核心差异化

```
输入：某个 Polymarket 市场 ID
   ↓
Step 1: 从 Knowledge Graph 找到关联实体
Step 2: 从 Vector DB 找到相似历史市场 + 解决方案
Step 3: 从最近 7 天 Event 流中筛出相关新闻 / 推文 / 链上数据
Step 4: 构造 prompt → Claude Opus 深度推理
   - 列出支持 YES 的证据
   - 列出支持 NO 的证据
   - 给出基础概率 + 调整逻辑
   - 输出最终估算 + confidence
Step 5: 存入 Signal History
输出: AI 估算概率 + 推理链 + 证据
```

**Prompt 模板示例**（简化版）：

```
You are an expert prediction market analyst.

MARKET: {market_question}
CURRENT MARKET PRICE: {current_price}
RESOLUTION CRITERIA: {resolution_criteria}
RESOLUTION DATE: {resolution_date}

RELEVANT NEWS (last 7 days):
{news_items}

RELEVANT TWEETS:
{tweets}

SIMILAR HISTORICAL MARKETS:
{similar_markets_with_outcomes}

ONCHAIN ACTIVITY:
{whale_activity}

TASK:
1. List evidence supporting YES resolution
2. List evidence supporting NO resolution
3. Identify base rate from similar historical markets
4. Adjust base rate based on current evidence
5. Output your estimated probability and confidence

OUTPUT FORMAT (JSON):
{
  "evidence_yes": [...],
  "evidence_no": [...],
  "base_rate": 0.XX,
  "base_rate_reasoning": "...",
  "adjustments": [...],
  "estimated_probability": 0.XX,
  "confidence": 0.XX,
  "key_uncertainty": "..."
}
```

#### Module B: News Correlation（新闻关联）

实时新闻流入 → 提取实体 → 关联到现有市场 → 判断影响方向 → 推送给相关用户。

#### Module C: Pattern Detection（模式识别）

监控链上巨鲸地址行为 → 发现异常 → 触发警报。

#### Module D: Backtest Engine（回测引擎）

历史信号回测 → 验证 alpha 是否真实 → 公开发布。

### 5.3 Prompt 管理

- 所有 prompt 模板版本化（Git 管理）
- A/B 测试不同 prompt 策略
- 每个信号记录用的是哪个 prompt 版本——可追溯优化

```python
class PromptTemplate:
    name: str
    version: str  # semver: "1.0.0"
    template: str
    expected_output_schema: dict
    created_at: datetime
    metrics: dict  # 历史表现指标
```

### 5.4 成本控制

| 模型 | 输入价 | 输出价 | 用途 |
|------|--------|--------|------|
| Claude Opus 4.7 | $15/M | $75/M | 关键概率判断 |
| GPT-5 mini | $0.5/M | $2/M | 高频分类 |
| Gemini 2 Pro | $7/M | $21/M | 长上下文 |
| text-embedding-3 | $0.13/M | - | 嵌入向量 |

**预算上限硬约束**：MVP $2000/月，按趋势调整。

### 5.5 失败处理

- API 调用失败：重试 3 次 + 指数退避
- 模型超时：降级到更快模型 + 标注 confidence 下调
- 输出格式异常：Pydantic 校验 + 重新生成

---

## 6. Layer 5: Signal & Strategy Layer（信号与策略层）

把 AI 推理结果转化为用户可消费的"产品"。

### 6.1 Signal Engine（信号引擎）

```python
class SignalGenerator:
    """定期扫描所有市场，找出高 EV 机会"""

    def run_daily_scan(self):
        for market in active_markets():
            try:
                ai_result = probability_engine.estimate(market)
                edge = ai_result.probability - market.current_price

                if abs(edge) > 0.05 and ai_result.confidence > 0.7:
                    signal = Signal(
                        market_id=market.id,
                        edge=edge,
                        confidence=ai_result.confidence,
                        ai_probability=ai_result.probability,
                        reasoning=ai_result.reasoning,
                    )
                    self.publish(signal)
                    self.record_to_history(signal)
            except Exception as e:
                logger.error(f"Failed to scan {market.id}: {e}")

    def publish(self, signal: Signal):
        # 推送到 Web feed、Telegram bot、Email digest
        ...
```

**扫描频率**：
- 高优先级市场（交易量 top 100）：每小时
- 中优先级市场：每 6 小时
- 低优先级市场：每日

### 6.2 Portfolio Monitor（持仓监控）

```python
class PortfolioMonitor:
    """监控用户持仓，新闻事件触发警报"""

    def on_news_event(self, event: Event):
        affected_markets = self.find_related_markets(event)
        affected_users = self.find_users_with_positions(affected_markets)

        for user in affected_users:
            alert = self.build_alert(user, event, affected_markets)
            self.push_alert(user, alert)
```

### 6.3 Backtest Engine（回测引擎）

- 历史信号 vs 实际结果
- 不同策略组合的回测（高 confidence vs 低 confidence、不同市场类型）
- 公开发布 track record

```python
class BacktestEngine:
    def run(self, strategy: Strategy, period: TimeRange) -> BacktestResult:
        signals = self.get_signals(period)
        filtered = strategy.filter(signals)
        outcomes = self.resolve_outcomes(filtered)

        return BacktestResult(
            total_signals=len(filtered),
            accuracy=self.calc_accuracy(outcomes),
            roi=self.calc_roi(outcomes, strategy.position_sizing),
            sharpe=self.calc_sharpe(outcomes),
            max_drawdown=self.calc_drawdown(outcomes),
        )
```

### 6.4 Personalization（个性化）

- 基于用户兴趣 / 历史持仓 → 个性化推送
- 基于用户付费等级 → 信号优先级（鲸鱼优先）

---

## 7. Layer 6: Application Layer（应用层）

**地基阶段只做一个 App: Polymarket App**。其余预留接口。

### 7.1 Polymarket App（MVP 唯一应用）

#### View 1: Opportunity Feed（机会流）

- 今日 AI 推荐的高 EV 机会
- 卡片显示：
  - 市场名
  - 市场价 vs AI 估算
  - 偏离度 (Edge)
  - Confidence
  - 推理摘要（2-3 行）
  - "查看详情"按钮

#### View 2: Market Detail（市场详情）

- 完整 AI 分析
- 价格历史曲线 + AI 估算曲线（双线图）
- 完整推理链 + 证据引用（可点击展开）
- 相关新闻列表
- 鲸鱼活动
- "在 Polymarket 下单"按钮（跳转，不托管）

#### View 3: Portfolio Dashboard（我的持仓）

- 自动读取用户钱包持仓
- 每个持仓的健康度评分
- 新闻触发的警报列表
- 历史交易 PnL

### 7.2 Phase 2+ App 预留

```
KalshiApp:    类似结构，换 Adapter
CryptoApp:    换数据源 + 换 UI
SportsApp:    更下沉的用户
```

---

## 8. Layer 7: Distribution Layer（分发层）

### 8.1 MVP 渠道

| 渠道 | 优先级 | 用途 |
|------|--------|------|
| Web App | P0 | 主战场，所有功能 |
| Telegram Bot | P0 | 推送 + 简单查询 |
| Email | P1 | 每日 digest |
| API | P2 | Premium 用户编程接入 |

### 8.2 Telegram Bot 设计

Crypto 用户主战场，优先级与 Web 同高。

**指令**：
- `/scan` → 今日机会
- `/watch <market_id>` → 关注某市场
- `/portfolio` → 我的持仓
- `/alert` → 配置警报
- `/track <handle>` → 跟踪某个钱包

**主动推送**：
- 高 EV 机会（Pro+）
- 持仓警报
- 鲸鱼异动（Premium+）

### 8.3 Phase 2+ 渠道

- Mobile App（iOS + Android）
- AI Agent SDK：让别人的 Agent 调用你的信号
- Chrome Extension：浏览 Polymarket 时浮层显示 AI 分析

---

## 9. 数据流详细图

### 9.1 实时数据 ingestion 流

```
[External Source] → [Adapter] → [Event Stream(Kafka/Redis)] →
   ├→ [Vector Embedding] → [Vector DB]
   ├→ [Entity Extraction] → [Knowledge Graph]
   ├→ [Storage] → [PostgreSQL]
   └→ [Trigger Check] → [Notification Queue]
```

### 9.2 用户请求"今日机会"流

```
[User Web Request] →
   [API Gateway] →
   [Auth Check] →
   [Subscription Check] →
   [Signal Service] →
     ├→ [Cache Check (Redis)]
     │    └→ Hit: Return cached
     │    └→ Miss: Continue
     ├→ [Signal Engine] →
     │    └→ [Probability Engine] →
     │         ├→ [Vector DB Search]
     │         ├→ [Knowledge Graph Query]
     │         ├→ [Recent Events Query]
     │         └→ [LLM Call (Claude Opus)]
     ├→ [Signal History Recording]
     └→ [Response Formatting] →
   [User]
```

### 9.3 用户订阅信号流

```
[Signal Generated] →
   [Personalization Filter] →
      ├→ [Match User Interests]
      ├→ [Check Paywall Tier]
      └→ [Format per Channel]
   [Distribution Fanout] →
      ├→ [Web Push]
      ├→ [Telegram Bot]
      ├→ [Email Queue]
      └→ [API Webhook]
```

---

## 10. 跨层关键设计：可扩展性的核心

### 10.1 单源 → 多源 → 跨源的演进路径

```
Phase 1: 单源（Polymarket）
   ↓
Phase 2: 多源（Polymarket + Kalshi + Crypto）
   Adapter 模式让这一步几乎零成本
   ↓
Phase 3: 跨源融合（同一事件在多个市场的套利信号）
   ↓
Phase 4: 协议化（任何人发布信号、订阅信号、形成市场）
```

### 10.2 信号从"产品功能"升级为"链上资产"

```
Phase 1: 信号 = 产品内容（订阅可见）
   ↓
Phase 2: 信号 = 可分享内容（带分享链接、追溯历史）
   ↓
Phase 3: 信号 = 链上 NFT（每条信号一个 NFT，发布者签名、订阅者付费）
   ↓
Phase 4: 信号 = 协议级资产
   信号准确率 → 信号发布者声誉 → 代币化
```

### 10.3 用户从"订阅者"升级为"贡献者 + 持币者"

```
Phase 1: 用户 = 付费订阅者
   ↓
Phase 2: 用户 = 内容贡献者（也可以发布自己的信号）
   ↓
Phase 3: 用户 = 代币持有者（参与治理 + 分享协议收入）
```

---

## 11. 数据库 Schema（MVP 完整版）

### 11.1 用户与订阅

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE,
    wallet_address VARCHAR(255) UNIQUE,
    privy_user_id VARCHAR(255) UNIQUE,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE subscriptions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    tier VARCHAR(50),  -- 'free' / 'pro' / 'premium' / 'whale'
    status VARCHAR(50),  -- 'active' / 'cancelled' / 'past_due'
    stripe_subscription_id VARCHAR(255),
    starts_at TIMESTAMPTZ,
    ends_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### 11.2 市场与事件

```sql
CREATE TABLE markets (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source VARCHAR(50),         -- 'polymarket' / 'kalshi' / ...
    source_market_id VARCHAR(255) UNIQUE,
    question TEXT,
    resolution_criteria TEXT,
    resolution_date TIMESTAMPTZ,
    status VARCHAR(50),         -- 'active' / 'resolved' / 'cancelled'
    current_price FLOAT,
    volume_total FLOAT,
    metadata JSONB,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_markets_status ON markets(status);
CREATE INDEX idx_markets_source ON markets(source);

CREATE TABLE market_price_history (
    market_id UUID REFERENCES markets(id),
    timestamp TIMESTAMPTZ,
    price FLOAT,
    volume FLOAT,
    PRIMARY KEY (market_id, timestamp)
);

-- TimescaleDB hypertable
SELECT create_hypertable('market_price_history', 'timestamp');

CREATE TABLE events (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source VARCHAR(50),
    source_id VARCHAR(255),
    event_type VARCHAR(50),
    timestamp TIMESTAMPTZ,
    payload JSONB,
    embedding VECTOR(1536),  -- pgvector extension
    indexed_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_events_source ON events(source);
CREATE INDEX idx_events_timestamp ON events(timestamp DESC);
CREATE INDEX idx_events_embedding ON events USING ivfflat (embedding vector_cosine_ops);
```

### 11.3 实体与关系

```sql
CREATE TABLE entities (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    type VARCHAR(50),
    name VARCHAR(500),
    aliases TEXT[],
    metadata JSONB,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE entity_relations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    from_entity_id UUID REFERENCES entities(id),
    to_entity_id UUID REFERENCES entities(id),
    relation_type VARCHAR(50),
    strength FLOAT,
    metadata JSONB,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE entity_event_links (
    entity_id UUID REFERENCES entities(id),
    event_id UUID REFERENCES events(id),
    relevance FLOAT,
    PRIMARY KEY (entity_id, event_id)
);

CREATE TABLE entity_market_links (
    entity_id UUID REFERENCES entities(id),
    market_id UUID REFERENCES markets(id),
    relevance FLOAT,
    PRIMARY KEY (entity_id, market_id)
);
```

<!--
═══════════════════════════════════════════════════════════════════════
  ⚠️  RECONSTRUCTED CONTENT — 内容重建说明
  原始文档在 §11.3 的 `entity_market_links` 表中途被截断
  （止于 `marke...`）。以下内容由 Claude 依据文档其余部分推断补全：
    1. `entity_market_links` 表的剩余列（market_id / relevance / 主键）
       —— 镜像 §4.2 的 `entity_event_links` 设计。
    2. §11.4 信号表 —— 由 §4.3 的 `SignalRecord` 模型反推得出。
  这些为推断内容，请以最终定稿/补充内容为准后再据此实施。
═══════════════════════════════════════════════════════════════════════
-->

### 11.4 信号历史（推断补全 · 源自 §4.3 `SignalRecord`）

> 下表由 `SignalRecord` pydantic 模型反推。字段命名、回填列与 paywall 分级
> 与 §4.3"最重要资产"设计原则保持一致。

```sql
CREATE TABLE signals (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    market_id UUID REFERENCES markets(id),
    market_source VARCHAR(50),          -- 'polymarket' / 'kalshi' / ...
    market_question TEXT,
    market_price_at_signal FLOAT,

    -- AI 输出
    ai_estimated_probability FLOAT,
    confidence FLOAT,
    reasoning TEXT,
    evidence_refs UUID[],               -- 引用的 event id 列表

    -- 可追溯
    prompt_version VARCHAR(50),
    model_used VARCHAR(100),

    -- 公开度
    user_visible BOOLEAN DEFAULT FALSE,
    paywall_tier VARCHAR(50),           -- 'free' / 'pro' / 'premium'

    -- 事后回填（关键资产）
    market_resolved_at TIMESTAMPTZ,
    actual_outcome BOOLEAN,
    signal_pnl_simulated FLOAT,
    accuracy_verified BOOLEAN DEFAULT FALSE,

    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_signals_market ON signals(market_id);
CREATE INDEX idx_signals_created ON signals(created_at DESC);
CREATE INDEX idx_signals_verified ON signals(accuracy_verified);
```

---

> **文档状态**：v0.1 草稿。第 11.3 节末尾及第 11.4 节为截断后的推断补全，
> 已在上方明确标注。后续补充原始内容时请覆盖标注区块。
