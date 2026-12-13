<sub>[工具](README.md)</sub>

<a id="-brokers--apis-for-systematic-traders"></a>
# 🏦 系统化交易者的券商与 API

选择券商时，重点关注其 **API**、**模拟交易**、**成本**以及**你需要的市场**。设置好[安全护栏](../chatgpt/guardrails.md)后，再将其连接到 Codex。

| 交易平台 | 市场 | 模拟交易 | MCP 服务器与工具 |
|---|---|---|---|
| **Alpaca** | 美国股票、ETF、期权、加密货币 | ✅ 免费 | [quants.md/brokers/alpaca](https://quants.md/brokers/alpaca/) |
| **Interactive Brokers** | 全球股票、期货、期权、外汇、债券 | ✅ | [quants.md/brokers/interactive-brokers](https://quants.md/brokers/interactive-brokers/) |
| **tastytrade** | 美国期权、期货、股票 | 沙盒 | [quants.md/brokers/tastytrade](https://quants.md/brokers/tastytrade/) |
| **Charles Schwab** | 美国股票、期权 | 视情况而定 | [schwab-mcp](https://quants.md/mcps/schwab-mcp/) |
| **Public / Webull / Robinhood** | 美国多资产 | 视情况而定 | [Public](https://quants.md/brokers/public/) · [Webull](https://quants.md/brokers/webull/) · [Robinhood](https://quants.md/brokers/robinhood/) |
| **Zerodha (Kite)** | 印度 NSE/BSE、F&O | 通过第三方提供 | [quants.md/brokers/zerodha](https://quants.md/brokers/zerodha/) |
| **Trading 212** | 欧盟/英国股票与 ETF | 演示账户 | [quants.md/brokers/trading212](https://quants.md/brokers/trading212/) |
| **MetaTrader 5** | 外汇、差价合约 | 演示账户 | [quants.md/brokers/metatrader](https://quants.md/brokers/metatrader/) |
| **Binance / OKX / Kraken / Bitget / Coinbase** | 加密货币现货与衍生品 | 测试网 | [Binance](https://quants.md/brokers/binance/) · [OKX](https://quants.md/brokers/okx/) · [Kraken](https://quants.md/brokers/kraken/) · [Bitget](https://quants.md/brokers/bitget/) · [Coinbase](https://quants.md/brokers/coinbase/) |
| **CCXT**（100 多家交易所） | 加密货币 | 交易所测试网 | [quants.md/brokers/ccxt](https://quants.md/brokers/ccxt/) |
| **Hyperliquid** | 链上永续合约 | 测试网 | [quants.md/brokers/hyperliquid](https://quants.md/brokers/hyperliquid/) |
| **Polymarket / Kalshi** | 预测市场 | — | [Polymarket](https://quants.md/brokers/polymarket/) · [Kalshi](https://quants.md/brokers/kalshi/) |
| **QuantConnect** | 研究 + 通过多家券商实盘交易 | ✅ | [quants.md/brokers/quantconnect](https://quants.md/brokers/quantconnect/) |
| **TradingView** | 图表、Pine Script、提醒 | 模拟交易 | [quants.md/brokers/tradingview](https://quants.md/brokers/tradingview/) |

> 功能、费用和可用性会发生变化，也因国家/地区而异。开户前请查看各交易平台的官方网站。

<a id="what-to-check-before-choosing"></a>
## 选择前需要确认的事项

- [ ] API 文档是否完善、稳定，限流规则是否合理？
- [ ] 是否提供与实盘 API 相同的**模拟/沙盒**环境？
- [ ] API 密钥能否设置权限限制（禁止提现、IP 允许列表、子账户）？
- [ ] 实际成本：佣金、价差、外汇兑换、借券、资金费率、数据费用
- [ ] 平台是否在你居住地受到监管？客户资产如何获得保护？

[![向 ChatGPT 提问](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E6%88%91%20%E5%B1%85%E4%BD%8F%E5%9C%A8%5B%E5%9B%BD%E5%AE%B6%5D%EF%BC%8C%E6%83%B3%E7%94%A8%5B%E8%A7%84%E6%A8%A1%5D%E7%9A%84%E8%B4%A6%E6%88%B7%E7%B3%BB%E7%BB%9F%E5%8C%96%E4%BA%A4%E6%98%93%5B%E5%B8%82%E5%9C%BA%5D%E3%80%82%E8%AF%B7%E6%AF%94%E8%BE%83%E5%90%88%E9%80%82%E7%9A%84%E5%88%B8%E5%95%86%E5%9C%A8%20API%20%E8%B4%A8%E9%87%8F%E3%80%81%E6%A8%A1%E6%8B%9F%E4%BA%A4%E6%98%93%E3%80%81%E6%88%90%E6%9C%AC%E3%80%81%E7%9B%91%E7%AE%A1%E4%BB%A5%E5%8F%8A%20ChatGPT%2FMCP%20%E9%9B%86%E6%88%90%E6%96%B9%E9%9D%A2%E7%9A%84%E8%A1%A8%E7%8E%B0%EF%BC%8C%E5%B9%B6%E6%8E%A8%E8%8D%90%E4%B8%80%E5%A5%97%E4%BB%8E%E6%A8%A1%E6%8B%9F%E4%BA%A4%E6%98%93%E5%BC%80%E5%A7%8B%E7%9A%84%E6%96%B9%E6%A1%88%E3%80%82%E6%8F%90%E9%86%92%E6%88%91%E5%9C%A8%E5%90%84%E5%B9%B3%E5%8F%B0%E5%AE%98%E7%BD%91%E6%A0%B8%E5%AE%9E%E6%9C%80%E6%96%B0%E8%B4%B9%E7%94%A8%E5%92%8C%E5%8F%AF%E7%94%A8%E6%80%A7%E3%80%82)

提供 MCP 服务器的全部 24 家交易平台：[quants.md/brokers](https://quants.md/brokers/)

> [!TIP]
> **喜欢这里的内容吗？** 我几乎每天都会在 𝕏 上分享一项免费的量化/AI 交易资源。  
> [![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 在 **[hft.md](https://hft.md)** 用 3D 方式学习数学

---

<div align="center">

**[🗺️ 学习路线图](../learning-map/README.md)** · **[🏠 首页](../README.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 用 ChatGPT 进行交易](../chatgpt/README.md)**

[![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>由 <a href="https://x.com/waveking1314">@waveking1314</a> 制作 · 在 <a href="https://hft.md">hft.md</a> 学习数学 · 仅供教育用途，不构成投资建议</sub>

</div>
