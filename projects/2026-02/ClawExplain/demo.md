# 📺 ClawTrade 项目演示

## 🔗 在线 Demo

**前端应用**: [https://claw-trade.vercel.app](https://claw-trade.vercel.app) *(待部署)*

**后端 API**: [https://clawtrade-backend.railway.app](https://clawtrade-backend.railway.app) *(待部署)*

**GitHub 仓库**: [https://github.com/Jayden72Huang/ClawTrade](https://github.com/Jayden72Huang/ClawTrade)

---

## 📸 项目截图

### 1. 行情页面 - 实时加密货币价格

展示 12 种主流加密货币的实时价格、24小时涨跌幅等信息。

![行情页面](./screenshots/market-page.png)

**主要功能**:
- 实时价格显示（每30秒自动刷新）
- 24小时涨跌幅百分比
- 涨跌颜色标识（绿色上涨，红色下跌）
- 币种图标和名称展示

---

### 2. 交易页面 - 买入/卖出操作

选择币种后可以进行买入和卖出操作，支持AI交易建议。

![交易页面](./screenshots/trading-page.png)

**主要功能**:
- 币种选择下拉菜单
- 当前价格显示
- 价格趋势图表（Mock 数据）
- 买入/卖出输入框
- AI 交易建议按钮
- 持仓信息显示

---

### 3. AI 交易建议弹窗

点击"AI 建议"按钮后，系统会分析市场并给出交易建议。

![AI 建议弹窗](./screenshots/ai-suggestion.png)

**AI 建议内容**:
- 操作建议：BUY（买入）/ SELL（卖出）/ HOLD（持有）
- 信心指数：0-100%
- 建议理由：技术分析说明
- 推荐金额：建议投入金额

---

### 4. 持仓页面 - 资产概览

展示用户的所有持仓和资产分布情况。

![持仓页面](./screenshots/portfolio-page.png)

**主要功能**:
- 总资产价值计算（现金 + 持仓市值）
- 可用现金余额
- 持仓列表（币种、数量、平均价、当前价、盈亏）
- 资产分布饼图
- 盈亏百分比和金额显示

---

### 5. 交易信号页面 - 市场热点

展示涨跌幅超过 3% 的币种，帮助发现交易机会。

![交易信号页面](./screenshots/signals-page.png)

**主要功能**:
- 涨幅榜（24小时涨幅 > 3%）
- 跌幅榜（24小时跌幅 < -3%）
- 快速交易按钮

---

### 6. 交易历史页面

查看所有的交易记录，支持按时间倒序查看。

![交易历史页面](./screenshots/history-page.png)

**主要功能**:
- 交易时间显示
- 交易类型（买入/卖出）
- 币种信息
- 交易数量和价格
- 交易总额

---

## 🎥 功能演示视频

*(可选：如果有录制演示视频)*

**视频链接**: [YouTube 演示视频](https://youtube.com/xxx) *(待上传)*

**演示内容**:
1. 用户初始化流程
2. 查看实时行情
3. 执行买入操作
4. 查看AI交易建议
5. 执行卖出操作
6. 查看持仓和交易历史

---

## 🧪 测试账号

如果需要测试，可以使用以下信息：

- **用户名**: demo_user
- **初始资金**: $100,000
- **支持币种**: BTC, ETH, BNB, SOL, XRP, ADA, DOGE, MATIC, DOT, AVAX, LINK, UNI

---

## 📱 移动端适配

项目支持响应式设计，在移动端也能良好展示。

![移动端截图](./screenshots/mobile-view.png)

---

## 🔧 本地运行指南

### 快速启动

```bash
# 1. 克隆仓库
git clone https://github.com/Jayden72Huang/ClawTrade.git
cd ClawTrade

# 2. 启动后端
cd server
npm install
npm run dev

# 3. 启动前端
cd ../client
npm install
npm run dev

# 4. 访问应用
open http://localhost:5173
```

详细的部署和配置说明请参考 [README.md](./README.md)。

---

## 💡 技术亮点

1. **真实数据源**: 使用 CoinGecko API 获取真实的加密货币行情
2. **智能缓存**: 后端30秒缓存机制，平衡实时性和API限流
3. **AI 集成**: Python FastAPI 独立服务提供智能分析
4. **数据可视化**: Recharts 实现专业的图表展示
5. **类型安全**: TypeScript 提供完整的类型检查

---

## 📊 项目数据

- **代码行数**: ~3000+ 行
- **开发时间**: 5 天
- **使用的 AI 工具**: Claude Code, GitHub Copilot
- **API 接口数**: 8 个
- **支持币种数**: 12 种

---

## 🏆 黑客松提交

**参赛信息**:
- **活动名称**: OpenBuild & WeeklyHackathon AI*Web3 Growth Journey
- **赛道**: AI + Web3 应用
- **团队名称**: ClawExplain
- **提交时间**: 2026年2月

---

**项目持续更新中，欢迎 Star ⭐️**
