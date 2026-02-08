# 🚀 ClawTrade - AI驱动的加密货币模拟交易平台

> 基于真实行情数据的模拟交易系统，集成OpenClaw AI交易助手

## 📖 项目简介

ClawTrade 是一个功能完整的加密货币模拟交易平台，为用户提供无风险的交易学习环境。平台集成了AI交易助手，可以根据市场行情和用户资产状况提供智能交易建议，帮助新手快速掌握加密货币交易技巧。

### 核心特性

- ✅ **真实行情数据** - 通过 CoinGecko API 获取12种主流加密货币的实时价格
- ✅ **完整交易功能** - 买入/卖出/持仓管理/交易历史全流程支持
- ✅ **AI 交易助手** - 集成 OpenClaw 智能分析系统，提供交易建议
- ✅ **可视化图表** - 使用 Recharts 实现价格趋势图、持仓饼图等数据可视化
- ✅ **实时数据同步** - 后端缓存机制 + 前端自动刷新，保证数据时效性
- ✅ **虚拟资金系统** - 每个用户初始 $100,000 虚拟资金进行模拟交易

## 👥 团队信息

**团队名称**: ClawExplain
**成员**: Jayden Huang
**项目周期**: 2026年2月
**黑客松**: OpenBuild & WeeklyHackathon AI*Web3 Growth Journey

## 🏗️ 技术架构

### 技术栈

| 层级 | 技术选型 | 说明 |
|------|----------|------|
| **前端** | React 18 + Vite | 现代化的前端开发体验，快速热更新 |
| **UI组件** | Recharts | 数据可视化图表库 |
| **后端** | Node.js + Express | RESTful API 服务 |
| **数据库** | PostgreSQL + Prisma ORM | 可靠的关系型数据库 + 现代ORM |
| **AI服务** | Python + FastAPI | 独立的AI分析服务 |
| **行情数据** | CoinGecko API | 免费的加密货币行情接口 |
| **部署** | Vercel + Railway | 前端Vercel，后端Railway |

### 系统架构图

```
┌─────────────────────────────────────────────────────────────┐
│                         用户端                               │
│                    React + Vite 前端                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │  行情页  │  │  交易页  │  │  持仓页  │  │  历史页  │    │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘    │
└───────────────────────┬─────────────────────────────────────┘
                        │ HTTPS/REST API
        ┌───────────────┴───────────────┐
        │                               │
┌───────▼──────────┐          ┌────────▼─────────┐
│   Express 后端    │◄────────►│  AI 分析服务     │
│  - 交易接口       │  调用     │  - 技术分析      │
│  - 持仓管理       │          │  - 交易建议      │
│  - 用户认证       │          │  - 风险评估      │
└───────┬──────────┘          └──────────────────┘
        │
        │ Prisma ORM
        │
┌───────▼──────────┐          ┌──────────────────┐
│  PostgreSQL DB   │          │  CoinGecko API   │
│  - 用户数据      │◄────────│  - 实时行情      │
│  - 持仓记录      │  缓存    │  - 价格历史      │
│  - 交易历史      │          │                  │
└──────────────────┘          └──────────────────┘
```

### 数据库设计

**User 表**
- id: 用户唯一标识
- username: 用户名
- cash: 可用资金余额
- created_at: 创建时间

**Position 表** (持仓记录)
- id: 持仓ID
- user_id: 用户ID
- coin_id: 币种ID (如 "bitcoin")
- symbol: 币种符号 (如 "BTC")
- name: 币种名称
- quantity: 持仓数量
- avg_price: 平均买入价格

**Trade 表** (交易记录)
- id: 交易ID
- user_id: 用户ID
- type: 交易类型 (BUY/SELL)
- coin_id: 币种ID
- symbol: 币种符号
- quantity: 交易数量
- price: 交易价格
- amount_usd: 交易金额
- created_at: 交易时间

## 💡 核心功能实现

### 1. 实时行情获取

通过 CoinGecko API 获取12种主流加密货币的实时价格，后端实现30秒缓存机制，避免频繁请求导致的限流问题。

```javascript
// 后端价格服务缓存机制
class PriceService {
  private cache: Map<string, CachedPrice> = new Map();
  private CACHE_TTL = 30000; // 30秒缓存

  async getPrices() {
    if (this.isCacheValid()) {
      return this.cache.get('prices');
    }
    const prices = await fetchFromCoinGecko();
    this.updateCache(prices);
    return prices;
  }
}
```

### 2. 交易系统

实现完整的买入/卖出逻辑，包括资金检查、持仓更新、交易记录等。

**买入流程**:
1. 验证用户资金是否充足
2. 获取当前币种实时价格
3. 计算购买数量
4. 更新用户余额
5. 创建或更新持仓记录（计算平均价）
6. 记录交易历史

**卖出流程**:
1. 验证用户持仓是否充足
2. 获取当前币种实时价格
3. 计算卖出金额
4. 更新用户余额
5. 减少或删除持仓记录
6. 记录交易历史

### 3. AI 交易助手集成

集成 Python 后端的 AI 分析服务，提供智能交易建议。

**AI 分析流程**:
1. 接收用户请求（币种、当前价格、用户资金）
2. 调用 AI 服务进行技术分析
3. 生成交易建议（BUY/SELL/HOLD）
4. 返回建议理由和推荐金额

```python
# AI 服务接口
@app.post("/api/openclaw/analyze")
async def analyze_trading_signal(request: TradingRequest):
    analysis = agent.analyze_market(
        coin_id=request.coin_id,
        current_price=request.current_price,
        user_cash=request.user_cash
    )
    return {
        "action": analysis.action,      # BUY/SELL/HOLD
        "confidence": analysis.confidence,  # 0-1
        "reason": analysis.reason,
        "suggested_amount": analysis.amount
    }
```

### 4. 数据可视化

使用 Recharts 实现多种图表展示：

- **价格趋势图**: 展示选定币种的价格历史（Mock 数据）
- **持仓饼图**: 按币种展示资产分布占比
- **涨跌幅排行**: 实时显示各币种24小时涨跌幅

## 📂 项目结构

```
ClawExplain/
├── README.md              # 项目说明文档
├── demo.md                # Demo 链接和截图
├── prompts.md             # AI 助手交互记录
│
├── frontend/              # 前端代码
│   ├── src/
│   │   ├── ClawTradeV2.jsx   # 主应用组件
│   │   ├── api.js            # API 客户端
│   │   ├── userSession.js    # 用户会话管理
│   │   └── main.jsx          # 入口文件
│   ├── package.json
│   └── vite.config.js
│
├── backend/               # 后端代码（未包含在提交中）
│   ├── src/
│   │   ├── index.ts          # Express 服务器
│   │   ├── db.ts             # Prisma 客户端
│   │   ├── priceService.ts   # 价格服务
│   │   └── routes/           # API 路由
│   │       ├── trade.ts      # 交易接口
│   │       ├── portfolio.ts  # 持仓接口
│   │       ├── market.ts     # 行情接口
│   │       └── auth.ts       # 用户认证
│   └── prisma/
│       └── schema.prisma     # 数据库模型
│
└── ai-service/            # AI 分析服务（未包含在提交中）
    ├── api_server.py      # FastAPI 服务器
    └── crypto_quant_agent/ # AI 分析模块
```

## 🎯 API 接口文档

### 用户认证

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/auth/init-session` | 初始化用户会话，创建/获取用户 |

**请求示例**:
```json
{
  "username": "demo_user",
  "deviceId": "device_12345"
}
```

**响应示例**:
```json
{
  "success": true,
  "user": {
    "id": "user_abc123",
    "username": "demo_user",
    "cash": 100000,
    "created_at": "2026-02-08T10:00:00Z"
  }
}
```

### 行情接口

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/market/prices` | 获取所有币种价格 |

**响应示例**:
```json
{
  "success": true,
  "data": {
    "bitcoin": {
      "id": "bitcoin",
      "symbol": "BTC",
      "name": "Bitcoin",
      "current_price": 81000,
      "price_change_percentage_24h": 2.5
    },
    ...
  },
  "timestamp": "2026-02-08T10:00:00Z"
}
```

### 交易接口

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/trade/buy` | 买入币种 |
| POST | `/api/trade/sell` | 卖出币种 |
| GET | `/api/trade/history` | 获取交易历史 |

### 持仓接口

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/portfolio` | 获取持仓概览 |

### AI 分析接口

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/openclaw/suggest` | 获取交易建议 |
| GET | `/api/openclaw/status` | AI 服务状态检查 |

## 🚀 部署说明

### 前端部署 (Vercel)

1. 连接 GitHub 仓库
2. 设置环境变量:
   - `VITE_API_URL`: 后端 API 地址
3. 构建配置:
   - Root Directory: `frontend`
   - Build Command: `npm run build`
   - Output Directory: `dist`

### 后端部署 (Railway)

1. 连接 GitHub 仓库
2. 添加 PostgreSQL 服务
3. 设置环境变量:
   - `DATABASE_URL`: 自动生成
   - `CORS_ORIGIN`: 前端域名
4. 部署命令: `npm run build && npm start`

### AI 服务部署 (Railway)

1. 部署 Python FastAPI 服务
2. 设置环境变量:
   - `PORT`: 8000
3. 启动命令: `uvicorn api_server:app --host 0.0.0.0 --port 8000`

## 📝 开发亮点

### 1. 用户体验优化
- 单页应用设计，无刷新切换页面
- 实时价格更新，每30秒自动刷新
- 响应式设计，适配移动端和桌面端
- 加载状态提示，提升交互体验

### 2. 性能优化
- 后端价格缓存机制，减少API调用
- 前端组件懒加载
- 数据库查询优化，使用索引加速

### 3. 代码质量
- TypeScript 类型安全
- Prisma ORM 简化数据库操作
- 模块化设计，易于维护和扩展
- 完善的错误处理机制

### 4. AI 集成
- 独立的 AI 服务，易于升级和替换
- RESTful API 通信，松耦合架构
- 支持多种技术分析指标

## 🔮 未来规划

- [ ] 增加更多加密货币支持（目前12种）
- [ ] 实现社交功能（用户排行榜、策略分享）
- [ ] 增强 AI 分析能力（深度学习模型）
- [ ] 添加回测功能（历史数据回测交易策略）
- [ ] 支持模拟期货交易
- [ ] 移动端原生应用开发

## 📄 开源协议

MIT License - 仅供学习使用，不构成投资建议

## 🙏 致谢

- [CoinGecko](https://www.coingecko.com/) - 提供免费的加密货币行情数据
- [OpenBuild](https://openbuild.xyz/) - 举办本次黑客松活动
- [Recharts](https://recharts.org/) - 优秀的 React 图表库
- [Prisma](https://www.prisma.io/) - 现代化的 ORM 工具

---

**项目开发**: ClawExplain 团队
**联系方式**: [GitHub Issues](https://github.com/Jayden72Huang/ClawTrade/issues)

**祝你交易愉快！** 📈💰
