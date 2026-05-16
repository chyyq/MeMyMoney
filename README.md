# Me My Money

一个本地运行的每日美股策略工作台。首页聚焦三件事：

- 今日策略结论：根据行情、新闻、X/YouTube 信号和你的历史执行结果给出买入、卖出或等待建议。
- 执行记录入口：记录每笔交易的盈亏、价格、数量和复盘备注。
- 实时账户情况：维护权益、现金、日内盈亏、累计盈亏和单笔风险预算。

> 这不是投资建议，也不能保证“最高胜率”。它是一个用于聚合信息、记录反馈、持续调整策略权重的个人决策辅助工具。

## 本地运行

```bash
npm run dev
```

打开：

```text
http://localhost:5177
```

如果你的系统 `node` 被 Windows 权限拦住，可以直接使用 Codex 自带 Node：

```powershell
& 'C:\Users\28931\.cache\codex-runtimes\codex-primary-runtime\dependencies\node\bin\node.exe' server.js
```

不填写 API key 时，页面会使用示例行情和示例来源，方便先验证流程。

## API 配置

在项目根目录创建 `.env`，填入你想启用的服务：

```text
ALPHA_VANTAGE_API_KEY=       # 新闻与情绪
TWELVE_DATA_API_KEY=         # 行情报价
X_BEARER_TOKEN=              # X API v2 recent search
YOUTUBE_API_KEY=             # YouTube Data API v3 search
X_ACCOUNTS=unusual_whales,zerohedge,StockMKTNewz
YOUTUBE_QUERIES=market open today,stock market analysis today
WATCHLIST=SPY,QQQ,NVDA,TSLA,AAPL,MSFT
```

官方文档：

- Alpha Vantage: https://www.alphavantage.co/documentation/
- Twelve Data: https://twelvedata.com/docs
- X API: https://developer.x.com/en/docs/twitter-api
- YouTube Data API: https://developers.google.com/youtube/v3/getting-started

## 数据保存

账户和交易记录保存在：

```text
data/state.json
```

你可以定期备份这个文件，后续也可以改造成 SQLite 或 PostgreSQL。

## 部署成网页

这个项目不是纯静态网页，因为它有 `/api/dashboard`、交易记录保存和 `data/state.json`。部署时请选择能运行 Node 服务的平台，比如 Render、Railway、Fly.io 或一台 VPS。

通用设置：

- Build command: 留空或 `npm install`
- Start command: `npm start`
- Node version: 18 或更高
- Port: 平台通常会自动注入 `PORT`，本项目已支持

如果你要长期公开访问，建议下一步加入登录、数据库和密钥管理，避免任何人都能改你的交易记录。
