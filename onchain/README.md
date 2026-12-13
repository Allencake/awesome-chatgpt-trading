<a id="-on-chain--crypto-quant"></a>
# 🪙 链上与加密量化

加密市场全天候运行，公开订单簿和交易记录，并拥有其他市场没有的工具（永续合约、AMM、链上预测市场）。这让它成为量化新手最好的练习场，也最容易让人爆仓。

| 页面 | 内容简介 |
|---|---|
| [🔄 DeFi 与 AMM](defi-and-amms.md) | 自动做市商如何为交易定价、无常损失、把 LP 做成做空波动率、MEV |
| [🔎 链上数据](onchain-data.md) | 链上可以衡量什么、免费数据源、哪些信号有证据支持 |
| [🎲 预测市场](prediction-markets.md) | Polymarket 与 Kalshi：将价格视为概率、校准、仓位规模 |

<a id="crypto-strategies-in-the-library"></a>
## 资料库中的加密策略

- [加密趋势跟踪](../strategies/crypto/crypto-trend-following.md)（含[可运行代码](../code/strategies/crypto_trend.py)）
- [加密因子：规模与动量](../strategies/crypto/crypto-cross-sectional-factors.md)
- [资金费率套利 / 现货与期货基差套利](../strategies/crypto/funding-rate-basis.md)
- [做市](../strategies/market-microstructure/market-making.md) · [订单簿失衡](../strategies/market-microstructure/order-book-imbalance.md) · [预测市场定价偏差](../strategies/market-microstructure/prediction-market-mispricing.md)

<a id="how-crypto-is-different-read-before-trading"></a>
## 加密市场有何不同（交易前必读）

| 差异 | 对你的影响 |
|---|---|
| 24/7 市场 | 按 365 天年化；周末也会出现跳空；你需要自动化或设置限额 |
| 波动率是股票的 3–5 倍 | 相同风险下，仓位必须小得多 |
| 永续合约 + 资金费率 | 杠杆很容易使用，清算也会自动触发，因此你的止损可能就是交易所的强平引擎 |
| 交易所 / 交易对手风险 | Mt. Gox、FTX：如果交易平台倒闭，你的优势毫无意义。分散到多个平台，并提取利润 |
| 幸存者偏差极其严重 | 成千上万种已归零的币不会出现在今天的列表中 |
| 智能合约风险 | DeFi 代码可能遭到攻击；审计能降低风险，但无法消除风险 |
| 数据质量参差不齐 | 部分平台存在刷量和虚假成交量：请使用信誉良好的交易所数据 |

<a id="mcp-servers-for-crypto-they-work-in-codex-too"></a>
## 加密货币 MCP 服务器（在 Codex 中也能使用）

- 数据：[CoinGecko MCP](https://quants.md/mcps/coingecko-mcp/)（无需密钥） · [DexPaprika MCP](https://quants.md/mcps/dexpaprika-mcp/) · [Bitquery MCP](https://quants.md/mcps/bitquery-mcp/) · [0xArchive MCP](https://quants.md/mcps/0xarchive-mcp/)（Hyperliquid/Lighter 历史数据）
- 交易平台：[CCXT](https://quants.md/brokers/ccxt/) · [Hyperliquid](https://quants.md/brokers/hyperliquid/) · [OKX](https://quants.md/brokers/okx/) · [Binance](https://quants.md/brokers/binance/) · [Kraken](https://quants.md/brokers/kraken/) · [Coinbase AgentKit](https://quants.md/brokers/coinbase/)
- 免费追踪巨鲸和聪明钱：[hft.md/insider](https://hft.md/insider/)

[![向 ChatGPT 提问](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E6%88%91%E6%98%AF%E6%83%B3%E8%A6%81%E7%B3%BB%E7%BB%9F%E5%8C%96%E4%BA%A4%E6%98%93%E7%9A%84%E5%8A%A0%E5%AF%86%E8%B4%A7%E5%B8%81%E4%BA%A4%E6%98%93%E8%80%85%E3%80%82%E8%AF%B7%E7%BB%99%E6%88%91%E4%B8%80%E4%BB%BD%E4%B8%BA%E6%9C%9F%204%20%E5%91%A8%E7%9A%84%E5%8A%A0%E5%AF%86%E9%87%8F%E5%8C%96%E5%AD%A6%E4%B9%A0%E8%AE%A1%E5%88%92%EF%BC%9A%E7%AC%AC%201%20%E5%91%A8%E5%AD%A6%E4%B9%A0%E6%95%B0%E6%8D%AE%E5%92%8C%E6%94%B6%E7%9B%8A%EF%BC%8C%E7%AC%AC%202%20%E5%91%A8%E5%AD%A6%E4%B9%A0%E8%B6%8B%E5%8A%BF%E5%92%8C%E6%B3%A2%E5%8A%A8%E7%8E%87%E4%BB%93%E4%BD%8D%E7%AE%A1%E7%90%86%EF%BC%8C%E7%AC%AC%203%20%E5%91%A8%E5%AD%A6%E4%B9%A0%E8%B5%84%E9%87%91%E8%B4%B9%E7%8E%87%E5%92%8C%E5%9F%BA%E5%B7%AE%E4%BA%A4%E6%98%93%EF%BC%8C%E7%AC%AC%204%20%E5%91%A8%E5%AD%A6%E4%B9%A0%E9%A3%8E%E9%99%A9%E7%AE%A1%E7%90%86%E5%92%8C%E4%BA%A4%E6%98%93%E6%89%80%E5%AE%89%E5%85%A8%E3%80%82%E6%AF%8F%E5%91%A8%E8%AF%B7%E5%88%97%E5%87%BA%E8%A6%81%E6%8E%8C%E6%8F%A1%E7%9A%84%E6%A6%82%E5%BF%B5%E3%80%81%E4%B8%80%E4%B8%AA%E4%BD%BF%E7%94%A8%20ccxt%20%E6%88%96%E5%85%8D%E8%B4%B9%E6%95%B0%E6%8D%AE%E7%9A%84%20Python%20%E5%B0%8F%E9%A1%B9%E7%9B%AE%EF%BC%8C%E4%BB%A5%E5%8F%8A%E4%B8%80%E4%B8%AA%E9%9C%80%E8%A6%81%E9%81%BF%E5%85%8D%E7%9A%84%E5%B8%B8%E8%A7%81%E9%94%99%E8%AF%AF%E3%80%82)

> [!TIP]
> **喜欢这些内容吗？** 我几乎每天都会在 𝕏 发布新的免费量化 / AI 交易资源。  
> [![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 用 **[hft.md](https://hft.md)** 学习 3D 数学

---

<div align="center">

**[🗺️ 学习路线图](../learning-map/README.md)** · **[🏠 首页](../README.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 用 ChatGPT 做交易](../chatgpt/README.md)**

[![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>由 <a href="https://x.com/waveking1314">@waveking1314</a> 制作 · 在 <a href="https://hft.md">hft.md</a> 学习数学 · 仅供学习，不构成投资建议</sub>

</div>
