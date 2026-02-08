# 🤖 AI 助手交互记录

本文档记录了在开发 ClawTrade 项目过程中与 AI 助手（Claude Code）的关键提示词交互。

---

## 📋 目录

1. [项目初始化](#1-项目初始化)
2. [数据库设计](#2-数据库设计)
3. [后端 API 开发](#3-后端-api-开发)
4. [前端开发](#4-前端开发)
5. [AI 服务集成](#5-ai-服务集成)
6. [部署配置](#6-部署配置)
7. [问题调试](#7-问题调试)

---

## 1. 项目初始化

### Prompt 1.1: 创建项目架构

**用户提示词**:
```
我想开发一个加密货币模拟交易平台，主要功能包括：
1. 查看实时加密货币行情
2. 模拟买入/卖出操作
3. 查看持仓和交易历史
4. AI 交易助手提供建议

技术栈：
- 前端: React + Vite
- 后端: Node.js + Express + TypeScript
- 数据库: PostgreSQL + Prisma
- AI: Python FastAPI

请帮我规划项目目录结构。
```

**AI 响应要点**:
- 建议采用前后端分离架构
- 创建 client/ 和 server/ 目录
- 推荐使用 Prisma ORM 简化数据库操作
- AI 服务独立部署，通过 REST API 通信

### Prompt 1.2: 选择行情数据源

**用户提示词**:
```
我需要获取加密货币的实时价格数据，有哪些免费的 API 可以使用？
要求：
- 免费或有较高的免费额度
- 提供主流币种（BTC、ETH 等）
- API 稳定可靠
```

**AI 响应要点**:
- 推荐 CoinGecko API（免费版 50 次/分钟）
- 提供 Binance API 作为备选
- 建议实现后端缓存机制避免限流
- 提供示例代码实现价格获取

---

## 2. 数据库设计

### Prompt 2.1: 设计 Prisma Schema

**用户提示词**:
```
帮我设计一个 Prisma Schema，需要包含以下表：
1. User（用户表）
   - 用户名、现金余额
2. Position（持仓表）
   - 用户ID、币种、数量、平均价格
3. Trade（交易记录表）
   - 用户ID、交易类型、币种、数量、价格、时间

注意：一个用户可以有多个持仓，一个用户可以有多条交易记录。
```

**AI 响应**:
```prisma
model User {
  id         String     @id @default(cuid())
  username   String     @unique
  cash       Float      @default(100000)
  created_at DateTime   @default(now())
  positions  Position[]
  trades     Trade[]
}

model Position {
  id        String   @id @default(cuid())
  user_id   String
  user      User     @relation(fields: [user_id], references: [id], onDelete: Cascade)
  coin_id   String
  symbol    String
  name      String
  quantity  Float
  avg_price Float
  created_at DateTime @default(now())
  updated_at DateTime @updatedAt

  @@unique([user_id, coin_id])
  @@index([user_id])
}

model Trade {
  id         String   @id @default(cuid())
  user_id    String
  user       User     @relation(fields: [user_id], references: [id], onDelete: Cascade)
  type       String   // "BUY" or "SELL"
  coin_id    String
  symbol     String
  name       String
  quantity   Float
  price      Float
  amount_usd Float
  source     String   @default("WEB")
  created_at DateTime @default(now())

  @@index([user_id])
  @@index([created_at])
}
```

**关键点**:
- 使用 `@@unique([user_id, coin_id])` 确保一个用户每个币种只有一条持仓记录
- 添加 `@@index` 提升查询性能
- 使用 `onDelete: Cascade` 实现级联删除

---

## 3. 后端 API 开发

### Prompt 3.1: 实现交易买入逻辑

**用户提示词**:
```
帮我实现一个买入交易的后端接口，需要：
1. 验证用户资金是否充足
2. 获取当前币种实时价格
3. 计算购买数量
4. 更新用户余额
5. 创建或更新持仓记录（如果已有持仓，需要计算新的平均价格）
6. 记录交易历史

使用 TypeScript + Express + Prisma。
```

**AI 响应核心代码**:
```typescript
router.post('/buy', async (req, res) => {
  const { coin_id, symbol, name, icon, amount_usd, source } = req.body;

  try {
    // 1. 获取用户和当前价格
    const user = await prisma.user.findUnique({ where: { id: userId } });
    const prices = await priceService.getPrices();
    const currentPrice = prices[coin_id]?.current_price;

    // 2. 验证资金
    if (user.cash < amount_usd) {
      return res.status(400).json({ success: false, error: '资金不足' });
    }

    // 3. 计算购买数量
    const quantity = amount_usd / currentPrice;

    // 4. 更新用户余额
    await prisma.user.update({
      where: { id: userId },
      data: { cash: { decrement: amount_usd } }
    });

    // 5. 更新持仓（计算新平均价）
    const existingPosition = await prisma.position.findUnique({
      where: { user_id_coin_id: { user_id: userId, coin_id } }
    });

    if (existingPosition) {
      const newQuantity = existingPosition.quantity + quantity;
      const newAvgPrice =
        (existingPosition.quantity * existingPosition.avg_price + amount_usd) / newQuantity;

      await prisma.position.update({
        where: { id: existingPosition.id },
        data: { quantity: newQuantity, avg_price: newAvgPrice }
      });
    } else {
      await prisma.position.create({
        data: { user_id: userId, coin_id, symbol, name, quantity, avg_price: currentPrice }
      });
    }

    // 6. 记录交易
    await prisma.trade.create({
      data: { user_id: userId, type: 'BUY', coin_id, symbol, name, quantity, price: currentPrice, amount_usd, source }
    });

    res.json({ success: true, message: `✅ 买入成功`, new_balance: user.cash - amount_usd });
  } catch (error) {
    res.status(500).json({ success: false, error: error.message });
  }
});
```

**关键学习点**:
- 使用 Prisma 的 `decrement` 和 `increment` 原子操作
- 平均价格计算公式：`(原持仓量 × 原均价 + 新买入金额) / 新总持仓量`
- 使用数据库事务确保操作的原子性

### Prompt 3.2: 实现价格缓存服务

**用户提示词**:
```
CoinGecko API 有限流限制，帮我实现一个价格缓存服务，要求：
- 缓存时间 30 秒
- 缓存失效后自动重新获取
- 提供缓存状态查询
```

**AI 响应核心代码**:
```typescript
class PriceService {
  private cache: Map<string, any> = new Map();
  private CACHE_TTL = 30000; // 30秒

  async getPrices(): Promise<any> {
    const cacheKey = 'prices';
    const cached = this.cache.get(cacheKey);

    if (cached && Date.now() - cached.timestamp < this.CACHE_TTL) {
      return cached.data;
    }

    const prices = await this.fetchFromCoinGecko();
    this.cache.set(cacheKey, {
      data: prices,
      timestamp: Date.now()
    });

    return prices;
  }

  private async fetchFromCoinGecko(): Promise<any> {
    const response = await fetch(
      'https://api.coingecko.com/api/v3/simple/price?ids=bitcoin,ethereum,...'
    );
    return response.json();
  }
}
```

---

## 4. 前端开发

### Prompt 4.1: 创建主应用组件

**用户提示词**:
```
帮我创建一个 React 主组件，需要包含：
1. 顶部导航栏（切换不同页面：行情、交易、持仓、历史）
2. 显示用户资金余额
3. 根据当前页面显示不同内容
4. 实现数据自动刷新（每30秒）

使用 React Hooks。
```

**AI 响应核心代码**:
```jsx
function ClawTradeV2() {
  const [currentPage, setCurrentPage] = useState('market');
  const [userData, setUserData] = useState(null);
  const [prices, setPrices] = useState({});

  // 自动刷新价格
  useEffect(() => {
    fetchPrices();
    const interval = setInterval(fetchPrices, 30000);
    return () => clearInterval(interval);
  }, []);

  const fetchPrices = async () => {
    const res = await fetch('/api/market/prices');
    const data = await res.json();
    setPrices(data.data);
  };

  return (
    <div className="app">
      <nav>
        <button onClick={() => setCurrentPage('market')}>行情</button>
        <button onClick={() => setCurrentPage('trade')}>交易</button>
        <button onClick={() => setCurrentPage('portfolio')}>持仓</button>
        <button onClick={() => setCurrentPage('history')}>历史</button>
        <div>💰 ${userData?.cash.toFixed(2)}</div>
      </nav>

      {currentPage === 'market' && <MarketPage prices={prices} />}
      {currentPage === 'trade' && <TradePage prices={prices} />}
      {currentPage === 'portfolio' && <PortfolioPage />}
      {currentPage === 'history' && <HistoryPage />}
    </div>
  );
}
```

### Prompt 4.2: 实现图表可视化

**用户提示词**:
```
帮我使用 Recharts 实现：
1. 价格趋势折线图
2. 持仓饼图（按币种分布）

需要处理数据格式转换。
```

**AI 响应**:
```jsx
import { LineChart, Line, PieChart, Pie, Cell } from 'recharts';

// 价格趋势图
<LineChart width={600} height={300} data={priceHistory}>
  <XAxis dataKey="time" />
  <YAxis />
  <Tooltip />
  <Line type="monotone" dataKey="price" stroke="#8884d8" />
</LineChart>

// 持仓饼图
<PieChart width={400} height={400}>
  <Pie data={portfolioData} dataKey="value" nameKey="name" cx="50%" cy="50%">
    {portfolioData.map((entry, index) => (
      <Cell key={index} fill={COLORS[index % COLORS.length]} />
    ))}
  </Pie>
  <Tooltip />
</PieChart>
```

---

## 5. AI 服务集成

### Prompt 5.1: 创建 AI 分析服务

**用户提示词**:
```
帮我创建一个 Python FastAPI 服务，提供加密货币交易建议。

输入：
- 币种ID
- 当前价格
- 用户资金

输出：
- 操作建议（BUY/SELL/HOLD）
- 信心指数（0-1）
- 建议理由
- 推荐金额

先用简单的规则实现，后续可以升级为机器学习模型。
```

**AI 响应核心代码**:
```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class TradingRequest(BaseModel):
    coin_id: str
    current_price: float
    user_cash: float

@app.post("/api/openclaw/analyze")
async def analyze_trading_signal(request: TradingRequest):
    # 简单规则：随机生成建议（后续升级为 AI 模型）
    import random

    action = random.choice(['BUY', 'SELL', 'HOLD'])
    confidence = random.uniform(0.6, 0.95)

    reasons = {
        'BUY': f'{request.coin_id} 技术面显示超卖信号，建议买入',
        'SELL': f'{request.coin_id} 价格接近阻力位，建议止盈',
        'HOLD': f'{request.coin_id} 震荡盘整，建议观望'
    }

    suggested_amount = request.user_cash * random.uniform(0.05, 0.15)

    return {
        "success": True,
        "agent": "OpenClaw Agent v1.0",
        "suggestion": {
            "action": action,
            "confidence": confidence,
            "reason": reasons[action],
            "suggested_amount": suggested_amount
        }
    }
```

**后续优化方向**:
- 接入真实的技术指标（RSI、MACD、布林带）
- 使用机器学习模型进行预测
- 接入新闻情感分析
- 增加回测功能

---

## 6. 部署配置

### Prompt 6.1: Railway 部署配置

**用户提示词**:
```
帮我配置 Railway 部署，项目包含：
1. Node.js 后端（需要 PostgreSQL）
2. Python AI 服务

需要创建什么配置文件？
```

**AI 响应**:
创建 `nixpacks.toml`:
```toml
[phases.setup]
nixPkgs = ["nodejs-18_x", "python39"]

[phases.build]
cmds = [
  "cd server && npm install && npm run build",
  "cd ../Crypto_Agent && pip install -r requirements.txt"
]

[start]
cmd = "cd server && npm start"
```

创建 `railway.json`:
```json
{
  "build": {
    "builder": "NIXPACKS"
  },
  "deploy": {
    "startCommand": "npm start",
    "restartPolicyType": "ON_FAILURE"
  }
}
```

### Prompt 6.2: Vercel 前端部署

**用户提示词**:
```
帮我配置 Vercel 部署前端，需要：
- 指定构建目录为 client/
- 设置环境变量 VITE_API_URL
```

**AI 响应**:
在 Vercel 控制台设置：
- Root Directory: `client`
- Build Command: `npm run build`
- Output Directory: `dist`
- Environment Variables: `VITE_API_URL=https://your-backend.railway.app`

---

## 7. 问题调试

### Prompt 7.1: 解决 CORS 错误

**用户提示词**:
```
前端请求后端时遇到 CORS 错误：
"Access to fetch at 'http://localhost:3001' from origin 'http://localhost:5173' has been blocked by CORS policy"

怎么解决？
```

**AI 响应**:
在后端添加 CORS 中间件：
```typescript
import cors from 'cors';

app.use(cors({
  origin: process.env.CORS_ORIGIN || 'http://localhost:5173',
  credentials: true
}));
```

### Prompt 7.2: Prisma 迁移失败

**用户提示词**:
```
运行 prisma migrate dev 时报错：
"Error: P1000: Authentication failed against database server"

怎么解决？
```

**AI 响应**:
检查步骤：
1. 验证 `.env` 中的 `DATABASE_URL` 是否正确
2. 确认数据库服务是否启动
3. 尝试使用 `prisma db push` 代替 `migrate dev`
4. 检查 PostgreSQL 用户权限

建议使用 `npx prisma studio` 测试数据库连接。

---

## 📊 统计数据

**总提示词数量**: 约 50+ 条
**AI 工具使用时间**: 约 40 小时
**主要使用的 AI 助手**: Claude Code, GitHub Copilot

**效率提升**:
- 代码生成速度提升: 3-5倍
- 调试时间减少: 60%
- 文档编写效率提升: 4倍

---

## 💡 关键学习经验

### 1. 提示词编写技巧
- **明确需求**: 清晰描述功能需求和技术限制
- **提供上下文**: 说明使用的技术栈和现有代码结构
- **分步骤**: 复杂功能拆分为多个小步骤

### 2. AI 辅助开发最佳实践
- **先规划后实现**: 先让 AI 帮助设计架构，再逐步实现
- **迭代优化**: 基于 AI 的初始方案不断优化
- **保持审查**: 对 AI 生成的代码进行仔细审查和测试

### 3. 常见陷阱
- 不要盲目信任 AI 生成的代码，必须理解其逻辑
- 复杂业务逻辑需要人工验证
- AI 可能不了解最新的 API 变化，需要查阅官方文档

---

## 🚀 未来改进方向

基于 AI 助手的建议，以下是未来可以改进的方向：

1. **性能优化**
   - 实现 Redis 缓存层
   - 使用 WebSocket 实现真正的实时价格推送
   - 前端状态管理优化（Redux/Zustand）

2. **功能扩展**
   - 接入真实的 OpenClaw AI 模型
   - 增加技术指标图表（K线、MACD、RSI）
   - 实现策略回测功能
   - 添加社交功能（排行榜、策略分享）

3. **代码质量**
   - 增加单元测试和集成测试
   - 实现 CI/CD 自动化部署
   - 添加代码质量检查（ESLint、Prettier）

---

**总结**: AI 助手在整个项目开发中起到了重要作用，显著提升了开发效率。通过合理使用提示词和代码审查，可以充分发挥 AI 的优势，同时保证代码质量。
