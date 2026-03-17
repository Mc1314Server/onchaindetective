# OnChainDetective - AI 链上侦探

<div align="center">

![OnChainDetective](https://img.shields.io/badge/OnChainDetective-AI%20链上侦探-blue)
![Binance Web3 Skills](https://img.shields.io/badge/Binance-Web3%20Skills%20API-yellow)
![License](https://img.shields.io/badge/license-MIT-green)
![Node](https://img.shields.io/badge/node-%3E%3D14.0.0-brightgreen)

**基于 Binance Web3 Skills API 的链上安全分析工具**

为 AI Agent 提供强大的区块链数据分析能力

[English](#english) | [中文](#中文)

</div>

---

## 中文

### 简介

OnChainDetective 是一个专为 AI Agent 设计的链上安全分析工具，基于 Binance Web3 Skills API，提供钱包调查、代币审计、Meme 代币追踪等功能。

### 功能特性

#### 🔍 AI 链上侦探
- **钱包持仓查询**：查询任意钱包地址的代币持仓
- **资金流向追踪**：分析钱包资产分布
- **风险评分**：综合评估地址风险等级（LOW/MEDIUM/HIGH）

#### 🛡️ 代币安全扫描
- **安全审计**：检测 Honeypot、Rug Pull、诈骗合约
- **风险评估**：返回风险等级（LOW/MEDIUM/HIGH）
- **税率检测**：检查买入/卖出税率
- **合约验证**：验证合约代码是否开源

#### 🚀 Meme 代币追踪
- **新币发现**：获取 Pump.fun、Four.meme 等平台新发行的 Meme 代币
- **迁移监控**：追踪即将迁移到 DEX 的代币
- **开发者分析**：分析开发者历史记录

#### 🔥 热门话题
- **AI 话题发现**：自动发现市场热门叙事
- **资金流向**：追踪话题相关代币的净流入
- **KOL/聪明钱追踪**：识别 KOL 和聪明钱持有的代币

### 支持的链

| 链 | chainId |
|---|---------|
| BSC | 56 |
| Solana | CT_501 |
| Ethereum | 1 |
| Base | 8453 |

### 安装

```bash
git clone https://github.com/Mc1314Server/OnChainDetective.git
cd OnChainDetective
npm install
```

### 使用方法

#### CLI 命令

```bash
# 调查钱包地址
node onchaindetective.js investigate <address> [chain] [depth]

# 扫描代币安全性
node onchaindetective.js scan <token_address> [chain]

# 获取 Meme 代币列表
node onchaindetective.js list [chain] [stage]

# 获取热门话题
node onchaindetective.js topics [chain] [stage]

# 获取交易信号
node onchaindetective.js signals [chain]
```

#### 示例

```bash
# 调查 BSC 地址
node onchaindetective.js investigate 0x1234567890abcdef... bsc 2

# 扫描 Solana 上的代币安全性
node onchaindetective.js scan ABC123... solana

# 获取 Solana 上新发布的 Meme 代币
node onchaindetective.js list solana NEW

# 获取热门话题
node onchaindetective.js topics solana VIRAL
```

#### 作为模块调用

```javascript
const { 
  investigateWallet, 
  scanMemeToken, 
  getNewMemeTokens,
  getHotTopics,
  getTradingSignal 
} = require('./onchaindetective');

// 调查钱包
const result = await investigateWallet('0x...', 'bsc', 2);

// 扫描代币安全性
const scan = await scanMemeToken('0xtoken...', 'bsc');

// 获取新 Meme 代币
const memes = await getNewMemeTokens('solana', 'NEW');

// 获取热门话题
const topics = await getHotTopics('solana', 'VIRAL');

// 获取交易信号
const signals = await getTradingSignal('solana');
```

### 在 AI Agent 中使用

用户可以通过自然语言与 AI Agent 交互：

```
调查这个钱包：0x1234...abcd
查看这个地址的持仓

扫描这个代币：0xtoken...address
检查这个代币是不是貔貅盘
这个代币安全吗？

获取热门 Meme 代币
查看最新的 Meme 币
发现即将迁移的代币

获取热门话题
查看趋势叙事
```

### API 参考

本工具基于 [Binance Web3 Skills API](https://github.com/binance/binance-skills-hub)。

| 功能 | API 端点 |
|-----|---------|
| 钱包持仓查询 | `GET /bapi/defi/v3/public/wallet-direct/buw/wallet/address/pnl/active-position-list` |
| 代币安全审计 | `POST /bapi/defi/v1/public/wallet-direct/security/token/audit` |
| Meme Rush 列表 | `POST /bapi/defi/v1/public/wallet-direct/buw/wallet/market/token/pulse/rank/list` |
| Topic Rush 列表 | `GET /bapi/defi/v1/public/wallet-direct/buw/wallet/market/token/social-rush/rank/list` |

### 环境变量配置

Binance Web3 Skills API 是公开 API，无需配置 API Key。

如需增强功能，可在 `.env` 文件中配置：

```env
BINANCE_API_KEY=your_api_key
BINANCE_SECRET_KEY=your_secret_key
```

### 免责声明

⚠️ 本工具仅供信息参考，不构成任何投资建议。区块链投资存在高风险，请自行研究后做出决策。

---

## English

### Introduction

OnChainDetective is an on-chain security analysis tool designed for AI Agents, built on Binance Web3 Skills API, providing wallet investigation, token audit, and meme token tracking capabilities.

### Features

#### 🔍 AI Detective
- **Wallet Holdings Query**: Query token holdings for any wallet address
- **Fund Flow Tracking**: Analyze wallet asset distribution
- **Risk Scoring**: Comprehensive address risk assessment (LOW/MEDIUM/HIGH)

#### 🛡️ Token Security Scan
- **Security Audit**: Detect Honeypot, Rug Pull, scam contracts
- **Risk Assessment**: Returns risk level (LOW/MEDIUM/HIGH)
- **Tax Detection**: Check buy/sell tax rates
- **Contract Verification**: Verify if contract code is open source

#### 🚀 Meme Token Tracking
- **New Token Discovery**: Get newly issued meme tokens from Pump.fun, Four.meme, etc.
- **Migration Monitoring**: Track tokens about to migrate to DEX
- **Developer Analysis**: Analyze developer history

#### 🔥 Hot Topics
- **AI Topic Discovery**: Automatically discover market hot narratives
- **Fund Flow**: Track net inflow of topic-related tokens
- **KOL/Smart Money Tracking**: Identify tokens held by KOLs and smart money

### Installation

```bash
git clone https://github.com/Mc1314Server/OnChainDetective.git
cd OnChainDetective
npm install
```

### Usage

```bash
# Investigate wallet
node onchaindetective.js investigate <address> [chain] [depth]

# Scan token security
node onchaindetective.js scan <token_address> [chain]

# Get meme token list
node onchaindetective.js list [chain] [stage]

# Get hot topics
node onchaindetective.js topics [chain] [stage]

# Get trading signals
node onchaindetective.js signals [chain]
```

### Disclaimer

⚠️ This tool is for informational purposes only and does not constitute investment advice. Blockchain investments carry high risks. Please conduct your own research before making decisions.

---

## License

MIT

## Acknowledgments

- [Binance Web3 Skills Hub](https://github.com/binance/binance-skills-hub)
