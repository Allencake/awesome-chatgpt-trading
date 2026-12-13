<sub>[链上量化](README.md)</sub>

<a id="-on-chain-data"></a>
# 🔎 链上数据

区块链是公开数据库：每一笔转账、兑换和清算都会被记录下来。这是独特的数据来源，但你在网上看到的大多数“链上 alpha”都只是未经验证的故事。把它当作其他信号一样处理：提出假设 → 严谨回测。

<a id="what-you-can-measure"></a>
## 可以衡量什么

| 类别 | 示例 | 常见用途 |
|---|---|---|
| 资金流 | 交易所流入/流出、稳定币铸造、跨链桥资金流 | 供需压力、风险偏好变化 |
| 持币者 | 巨鲸钱包余额、持币集中度、聪明钱钱包 | 仓位布局、交易拥挤度 |
| 衍生品 | 资金费率、未平仓量、清算、基差 | 杠杆与交易拥挤度；套利交易 |
| DeFi | TVL、DEX 成交量、借贷利用率、收益率 | 板块轮动、套利 |
| 供应量 | 代币解锁、归属计划、代币发行 | 可预测的抛售压力 |
| 网络 | 活跃地址、手续费、交易笔数 | 长期估值叙事（证据较弱）|

<a id="evidence-check"></a>
## 证据检验

- **有一定证据 / 机制清晰：** 资金费率与基差（套利收益）、清算连锁反应（短期）、代币解锁（供应事件）、稳定币资金流（流动性）。
- **证据较弱或结论不一：** “活跃地址能预测价格”、大多数链上“估值比率”、追踪单个巨鲸。
- 始终确认：数据在**当时**是否可用（之后是否修订过）？标签（例如“交易所钱包”）是否是**事后**才打上的？

<a id="free-sources"></a>
## 免费数据源

- DEX/资金池数据：[DexPaprika MCP](https://quants.md/mcps/dexpaprika-mcp/)（无需密钥）
- 市场数据：[CoinGecko MCP](https://quants.md/mcps/coingecko-mcp/)（无需密钥）
- DeFi 指标：[DefiLlama](https://defillama.com/)
- 跨链分析：[Bitquery MCP](https://quants.md/mcps/bitquery-mcp/)
- 永续合约历史数据：[0xArchive MCP](https://quants.md/mcps/0xarchive-mcp/)
- 原始合约状态：[onchain-mcp](https://quants.md/mcps/onchain-mcp/)
- 巨鲸与聪明钱追踪器（包括加密货币）：[hft.md/insider](https://hft.md/insider/)

更多内容见[数据源](../tools/data-sources.md#crypto--on-chain)。

[![向 ChatGPT 提问](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E5%B8%AE%E6%88%91%E4%B8%A5%E8%B0%A8%E5%9C%B0%E6%B5%8B%E8%AF%95%E4%B8%80%E4%B8%AA%E9%93%BE%E4%B8%8A%E4%BF%A1%E5%8F%B7%EF%BC%9A%E2%80%9C%E5%A4%A7%E9%87%8F%E7%A8%B3%E5%AE%9A%E5%B8%81%E6%B5%81%E5%85%A5%E4%BA%A4%E6%98%93%E6%89%80%E9%A2%84%E7%A4%BA%E6%9C%AA%E6%9D%A57%E5%A4%A9BTC%E6%94%B6%E7%9B%8A%E7%8E%87%E5%B0%86%E4%B8%8A%E5%8D%87%E2%80%9D%E3%80%82%E8%AF%B7%E5%86%99%E5%87%BA%E7%A0%94%E7%A9%B6%E8%AE%A1%E5%88%92%EF%BC%88%E6%95%B0%E6%8D%AE%E6%BA%90%E3%80%81%E5%A6%82%E4%BD%95%E9%81%BF%E5%85%8D%E9%92%B1%E5%8C%85%E6%A0%87%E7%AD%BE%E7%9A%84%E6%9C%AA%E6%9D%A5%E4%BF%A1%E6%81%AF%E6%8E%A2%E6%B5%8B%E5%81%8F%E5%B7%AE%E3%80%81%E5%85%B7%E4%BD%93%E4%BF%A1%E5%8F%B7%E3%80%81%E6%B5%8B%E8%AF%95%E6%96%B9%E6%B3%95%E3%80%81%E5%9F%BA%E5%87%86%E6%96%B9%E6%B3%95%EF%BC%8C%E4%BB%A5%E5%8F%8A%E4%BB%80%E4%B9%88%E7%BB%93%E6%9E%9C%E4%BC%9A%E4%BD%BF%E6%88%91%E4%BB%AC%E6%94%BE%E5%BC%83%E8%BF%99%E4%B8%AA%E5%81%87%E8%AE%BE%EF%BC%89%EF%BC%8C%E7%84%B6%E5%90%8E%E7%BB%99%E5%87%BAPython%E4%BB%A3%E7%A0%81%E6%A1%86%E6%9E%B6%E3%80%82)

> [!TIP]
> **喜欢这些内容吗？** 我几乎每天都会在 𝕏 上分享一个免费的量化 / AI 交易资源。  
> [![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 在 **[hft.md](https://hft.md)** 学数学

---

<div align="center">

**[🗺️ 学习路线图](../learning-map/README.md)** · **[🏠 首页](../README.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 用 ChatGPT 做交易](../chatgpt/README.md)**

[![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>由 <a href="https://x.com/waveking1314">@waveking1314</a> 制作 · 在 <a href="https://hft.md">hft.md</a> 学数学 · 仅供教育用途，不构成投资建议</sub>

</div>
