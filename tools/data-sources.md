<sub>[工具](README.md)</sub>

<a id="-data-sources"></a>
# 📡 数据源

好的研究始于你真正了解的数据。免费数据足以用于学习；在信任结果之前，先弄清它的局限。

<a id="stocks--etfs"></a>
## 股票与 ETF

| 来源 | 费用 | 说明 |
|---|---|---|
| 通过 [yfinance](https://github.com/ranaroussi/yfinance) 获取 Yahoo Finance 数据 | 免费 | 每日复权价格，历史数据尚可；非官方，偶尔有缺口；仅包含**当前**仍在交易的代码（存在幸存者偏差） |
| [Alpha Vantage](https://quants.md/mcps/alpha-vantage-mcp/) | 免费 API 密钥 / 付费 | 价格、基本面、含希腊值的期权、技术指标；提供官方 MCP 服务器 |
| [Massive（原 Polygon）](https://quants.md/mcps/mcp-massive/) | 免费套餐 / 付费 | 股票、期权、外汇、加密货币、新闻；官方 MCP |
| [Financial Datasets](https://quants.md/mcps/financial-datasets-mcp-server/) | 付费 | 面向 AI 智能体整理的价格、财报和监管申报数据 |
| [SEC EDGAR](https://www.sec.gov/edgar/search/) | 免费 | 美国官方申报文件；可使用 [edgartools](https://github.com/dgunning/edgartools) 或 [SEC EDGAR MCP](https://quants.md/mcps/sec-edgar-mcp/) |
| 券商 API（Alpaca、IBKR、Zerodha 等） | 需账户 | 实时数据往往是最好的免费来源，参见[券商与 API](brokers-and-apis.md) |
| [quants.md 上的印度市场数据](https://quants.md/brokers/zerodha/) | 免费 / 需账户 | 通过 Kite MCP 和社区服务器获取 NSE/BSE 数据 |

<a id="factors--academic-data"></a>
## 因子与学术数据

| 来源 | 说明 |
|---|---|
| [Ken French Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html) | 免费因子收益（市场、规模、价值、动量、盈利能力、投资），历史可追溯至 1926 年。用于检验“我的 alpha 是否只是因子暴露”必不可少。 |
| [AQR datasets](https://www.aqr.com/Insights/Datasets) | 免费因子和策略收益序列（价值、动量、质量、BAB、时间序列动量） |
| [Open Source Asset Pricing](https://www.openassetpricing.com/) | 免费提供 200 多种已发表股票收益预测因子的复现数据 |

<a id="macro"></a>
## 宏观数据

| 来源 | 说明 |
|---|---|
| [FRED](https://fred.stlouisfed.org/) | 超过 80 万条美国及全球宏观数据序列；另有 [FRED MCP 服务器](https://quants.md/mcps/fred-mcp-server/)。注意数据修订：要做时点分析，应使用 ALFRED 历史版本 |
| [World Bank](https://data.worldbank.org/)、[IMF](https://data.imf.org/)、[OECD](https://data.oecd.org/) | 跨国宏观数据 |

<a id="futures-fx--options"></a>
## 期货、外汇与期权

| 来源 | 说明 |
|---|---|
| 券商 API（IBKR） | 开户后可获取期货和期权数据 |
| [CBOE](https://www.cboe.com/) | VIX 和指数期权数据，部分免费 |
| [QuantConnect](https://quants.md/brokers/quantconnect/) | 平台内提供大量多资产数据集；官方 MCP |

<a id="crypto--on-chain"></a>
## 加密货币与链上数据

| 来源 | 说明 |
|---|---|
| 通过 [CCXT](https://github.com/ccxt/ccxt) 接入交易所 API | 可从 100 多家交易所免费获取 OHLCV、订单簿和资金费率 |
| [CoinGecko](https://quants.md/mcps/coingecko-mcp/) | 免费、无需 API 密钥的市场数据；托管式 MCP |
| [DexPaprika](https://quants.md/mcps/dexpaprika-mcp/) | 覆盖 30 多条链的 DEX 池和交易数据，无需 API 密钥 |
| [DefiLlama](https://defillama.com/) | TVL、收益率、费用、稳定币数据 |
| [Bitquery](https://quants.md/mcps/bitquery-mcp/) | 链上交易分析 |
| [0xArchive](https://quants.md/mcps/0xarchive-mcp/) | Hyperliquid 和 Lighter 的历史订单簿、交易和资金费率 |

请参阅[链上数据](../onchain/onchain-data.md)，了解哪些指标值得测量。

<a id="whos-trading-what-public-filings"></a>
## 谁在交易什么（公开申报）

13F 持仓、内部人交易、国会议员交易、卖空数据和巨鲸钱包：hft.md 汇总了 **[58 个免费追踪工具](https://hft.md/insider/)**；**[Jane Street 实时终端](https://hft.md/js-live/)** 展示了 Jane Street 报告的持仓。

<a id="data-hygiene-checklist"></a>
## 数据质量检查清单

- [ ] 已按拆股和分红复权（或自行处理）
- [ ] 已包含已退市或不再交易的资产，或已明确承认存在幸存者偏差
- [ ] 时间戳和时区已对齐
- [ ] 时点数据：使用当时已知的基本面 / 宏观数据，而非后来修订的数据
- [ ] 已抽样检查：绘图查看，留意尖峰和长时间横盘

[![向 ChatGPT 提问](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E6%88%91%E6%83%B3%E5%9C%A8%E9%9B%B6%E9%A2%84%E7%AE%97%E4%B8%8B%EF%BC%8C%E4%B8%BA%E7%BE%8E%E8%82%A1%E7%AD%96%E7%95%A5%E5%9B%9E%E6%B5%8B%E6%9E%84%E5%BB%BA%E4%B8%80%E4%BB%BD%E9%AB%98%E8%B4%A8%E9%87%8F%E7%9A%84%E6%97%A5%E9%A2%91%E6%95%B0%E6%8D%AE%E9%9B%86%E3%80%82%E8%AF%B7%E5%88%86%E6%AD%A5%E8%AE%B2%E8%A7%A3%E6%9C%80%E5%90%88%E9%80%82%E7%9A%84%E5%85%8D%E8%B4%B9%E6%95%B0%E6%8D%AE%E6%BA%90%E3%80%81%E5%A6%82%E4%BD%95%E5%A4%84%E7%90%86%E5%B9%B8%E5%AD%98%E8%80%85%E5%81%8F%E5%B7%AE%E3%80%81%E6%8B%86%E8%82%A1%E3%80%81%E5%88%86%E7%BA%A2%E5%92%8C%E9%80%80%E5%B8%82%EF%BC%8C%E5%A6%82%E4%BD%95%E5%AD%98%E5%82%A8%E6%95%B0%E6%8D%AE%EF%BC%88parquet%20%2B%20DuckDB%EF%BC%89%EF%BC%8C%E5%B9%B6%E6%8F%90%E4%BE%9B%E7%94%A8%20Python%20%E4%B8%8B%E8%BD%BD%E3%80%81%E9%AA%8C%E8%AF%81%E5%92%8C%E7%BC%93%E5%AD%98%E6%95%B0%E6%8D%AE%E7%9A%84%E4%BB%A3%E7%A0%81%E3%80%82)

> [!TIP]
> **喜欢这个项目吗？** 我几乎每天都会在 𝕏 上发布一个免费的量化 / AI 交易资源。  
> [![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 在 **[hft.md](https://hft.md)** 学数学

---

<div align="center">

**[🗺️ 学习路线图](../learning-map/README.md)** · **[🏠 首页](../README.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 用 ChatGPT 交易](../chatgpt/README.md)**

[![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>由 <a href="https://x.com/waveking1314">@waveking1314</a> 制作 · 在 <a href="https://hft.md">hft.md</a> 学习数学 · 仅供教育用途，不构成投资建议</sub>

</div>
