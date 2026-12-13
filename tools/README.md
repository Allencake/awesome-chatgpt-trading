<a id="-open-source-libraries-for-quant-trading"></a>
# 🧰 量化交易开源库

精选清单，带有明确的取舍。每个条目用一行说明**适用场景**。⭐ = 很好的入门选择。依赖某个项目之前，先查看它在 GitHub 上的最近提交日期；许多交易类库已经停止活跃维护。

**跳转到：** [回测](#backtesting--research-frameworks) · [实盘交易与机器人](#live-trading-engines--bots) · [加密货币](#crypto) · [指标](#indicators--technical-analysis) · [绩效、风险与组合分析](#performance-risk--portfolio-analytics) · [投资组合优化](#portfolio-optimisation) · [定价与衍生品](#pricing--derivatives) · [数据](#data-access) · [机器学习与 AI](#machine-learning--ai) · [时间序列](#time-series--statistics) · [存储与计算](#storage--compute) · [可视化](#visualisation) · [AI 交易代理](#ai-trading-agents)

> [!TIP]
> 想找能直接接入 **Codex** 的工具？请看 [MCP 服务器、技能与代理](../chatgpt/mcp-skills-agents.md) 和 **[quants.md](https://quants.md/mcps/)** 上的 MCP 服务器目录。93 个开源“仓库里的对冲基金”系统（含许可证和活跃度评级），请见 **[hft.md/open-hf](https://hft.md/open-hf/)**。

<a id="backtesting--research-frameworks"></a>
## 回测与研究框架

| 项目 | 语言 | 适用场景…… |
|---|---|---|
| ⭐ [backtesting.py](https://github.com/kernc/backtesting.py) | Python | 你需要一个小巧、易读的单资产回测器；它也是用 Codex 编写策略的绝佳起点 |
| ⭐ [vectorbt](https://github.com/polakowo/vectorbt) | Python | 你想借助 pandas/NumPy/Numba 快速测试数千种参数组合 |
| [bt](https://github.com/pmorissette/bt) | Python | 你的思路围绕投资组合和再平衡“算法”，而不是单笔交易展开 |
| [pysystemtrade](https://github.com/robcarver17/pysystemtrade) | Python | 你想要一套完整的期货趋势跟踪系统，风格类似 Rob Carver 的著作 |
| [Backtrader](https://github.com/mementum/backtrader) | Python | 你需要一个有大量教程的经典事件驱动框架（开发速度已放缓） |
| [Zipline (reloaded)](https://github.com/stefan-jansen/zipline-reloaded) | Python | 你想使用 Quantopian 风格的流水线 API，该项目由 ML4T 作者维护 |
| [PyBroker](https://github.com/edtechre/pybroker) | Python | 你想使用内置 walk-forward 和 bootstrap 指标的机器学习驱动策略 |
| [QuantConnect LEAN](https://github.com/QuantConnect/Lean) | C# / Python | 你想用一套引擎覆盖多种资产类别的研究、回测和实盘交易 |
| [NautilusTrader](https://github.com/nautechsystems/nautilus_trader) | Rust / Python | 你需要高性能，并希望回测和实盘使用完全相同的代码 |
| [hftbacktest](https://github.com/nkaz001/hftbacktest) | Rust / Python | 你在测试高频交易 / 做市策略，需要考虑队列位置和延迟 |
| [Qlib](https://github.com/microsoft/qlib) | Python | 你在端到端开展机器学习因子研究（Microsoft） |
| [cvxportfolio](https://github.com/cvxgrp/cvxportfolio) | Python | 你想使用斯坦福凸优化团队开发的多期优化与回测工具 |

<a id="live-trading-engines--bots"></a>
## 实盘交易引擎与机器人

| 项目 | 语言 | 适用场景…… |
|---|---|---|
| [Hummingbot](https://github.com/hummingbot/hummingbot) | Python | 在中心化和去中心化交易所做市与套利 |
| [Lumibot](https://github.com/Lumiwealth/lumibot) | Python | 轻松从回测过渡到多个经纪商的实盘交易 |
| [vn.py](https://github.com/vnpy/vnpy) | Python | 功能齐全、在中国市场广受欢迎的平台 |
| [ib_async](https://github.com/ib-api-reloaded/ib_async) | Python | 通过 Python 对接 Interactive Brokers（ib_insync 的后继项目） |
| [alpaca-py](https://github.com/alpacahq/alpaca-py) | Python | Alpaca 官方 SDK，提供免费模拟交易 |

<a id="crypto"></a>
## 加密货币

| 项目 | 语言 | 适用场景…… |
|---|---|---|
| ⭐ [CCXT](https://github.com/ccxt/ccxt) | JS / Python / 更多 | 用统一 API 对接 100 多家交易所：行情数据、订单、资金费率 |
| [Freqtrade](https://github.com/freqtrade/freqtrade) | Python | 功能完整的加密货币交易机器人，支持回测、超参数优化和模拟运行 |
| [Jesse](https://github.com/jesse-ai/jesse) | Python | 用于加密策略的清晰研究到实盘工作流 |
| [Cryptofeed](https://github.com/bmoscon/cryptofeed) | Python | 从多家交易所获取格式统一的实时 WebSocket 行情流 |
| [OctoBot](https://github.com/Drakkar-Software/OctoBot) | Python | 带网页界面的可配置机器人 |

<a id="indicators--technical-analysis"></a>
## 指标与技术分析

| 项目 | 语言 | 适用场景…… |
|---|---|---|
| [TA-Lib (Python wrapper)](https://github.com/TA-Lib/ta-lib-python) | C / Python | 快速计算 150 多种指标的标准库 |
| [pandas-ta-classic](https://github.com/xgboosted/pandas-ta-classic) | Python | 直接在 pandas DataFrame 上计算指标（由社区维护的分支） |
| [ta](https://github.com/bukosabino/ta) | Python | 轻量级、纯 pandas 指标库 |

<a id="performance-risk--portfolio-analytics"></a>
## 绩效、风险与投资组合分析

| 项目 | 语言 | 适用场景…… |
|---|---|---|
| ⭐ [QuantStats](https://github.com/ranaroussi/quantstats) | Python | 一行代码即可为收益序列生成完整的绩效报告 |
| [ffn](https://github.com/pmorissette/ffn) | Python | 快速计算绩效统计数据并使用辅助工具 |
| [empyrical-reloaded](https://github.com/stefan-jansen/empyrical-reloaded) | Python | 标准风险 / 收益指标（维护中的分支） |
| [pyfolio-reloaded](https://github.com/stefan-jansen/pyfolio-reloaded) | Python | 经典 Quantopian 风格绩效报告（维护中的分支） |

<a id="portfolio-optimisation"></a>
## 投资组合优化

| 项目 | 语言 | 适用场景…… |
|---|---|---|
| ⭐ [skfolio](https://github.com/skfolio/skfolio) | Python | Scikit-learn 风格的投资组合模型，并支持规范的交叉验证 |
| [PyPortfolioOpt](https://github.com/robertmartin8/PyPortfolioOpt) | Python | 用几行代码实现均值-方差、Black–Litterman、HRP |
| [Riskfolio-Lib](https://github.com/dcajasn/Riskfolio-Lib) | Python | 数十种风险度量（CVaR、回撤）和风险平价变体 |

<a id="pricing--derivatives"></a>
## 定价与衍生品

| 项目 | 语言 | 适用场景…… |
|---|---|---|
| [QuantLib](https://github.com/lballabio/QuantLib) | C++ (Python bindings) | 对债券、互换、期权进行工业级定价 |
| [FinancePy](https://github.com/domokane/FinancePy) | Python | 对固定收益、股票、外汇和信用衍生品进行清晰易读的定价与风险分析 |
| [py_vollib](https://github.com/vollib/py_vollib) | Python | 快速计算 Black–Scholes、隐含波动率和 Greeks |

<a id="data-access"></a>
## 数据接入

| 项目 | 语言 | 适用场景…… |
|---|---|---|
| ⭐ [yfinance](https://github.com/ranaroussi/yfinance) | Python | 从 Yahoo 免费获取日线 / 日内价格（非官方，适合学习） |
| [OpenBB](https://github.com/OpenBB-finance/OpenBB) | Python | 通过统一接口接入数十家数据提供商 |
| [pandas-datareader](https://github.com/pydata/pandas-datareader) | Python | 获取 FRED、Fama–French 因子及其他远程数据源 |
| [edgartools](https://github.com/dgunning/edgartools) | Python | 获取 SEC 文件、XBRL 基本面数据、13F 文件和内幕交易数据 |
| [AKShare](https://github.com/akfamily/akshare) | Python | 丰富的免费数据目录，尤其擅长中国市场 |
| [FinanceDatabase](https://github.com/JerBouma/FinanceDatabase) | Python | 查找代码：按类别整理的 30 多万个代码 |
| [FinanceToolkit](https://github.com/JerBouma/FinanceToolkit) | Python | 基于原始报表透明地计算比率和模型 |

更多内容：[数据源指南](data-sources.md)

<a id="machine-learning--ai"></a>
## 机器学习与 AI

| 项目 | 语言 | 适用场景…… |
|---|---|---|
| [scikit-learn](https://github.com/scikit-learn/scikit-learn) | Python | 线性模型、树模型、流水线：从这里开始 |
| [LightGBM](https://github.com/microsoft/LightGBM) / [XGBoost](https://github.com/dmlc/xgboost) | C++ / Python | 对表格特征进行梯度提升 |
| [PyTorch](https://github.com/pytorch/pytorch) | Python | 确实需要深度学习时使用 |
| [Machine Learning for Trading (code)](https://github.com/stefan-jansen/machine-learning-for-trading) | Python | 配套 ML4T 图书的数百个 Notebook |
| [FinRL](https://github.com/AI4Finance-Foundation/FinRL) | Python | 强化学习交易实验 |
| [FinGPT](https://github.com/AI4Finance-Foundation/FinGPT) | Python | 开源金融语言模型与数据集 |

<a id="time-series--statistics"></a>
## 时间序列与统计学

| 项目 | 语言 | 适用场景…… |
|---|---|---|
| ⭐ [statsmodels](https://github.com/statsmodels/statsmodels) | Python | 使用 t 统计量的回归、ADF 检验、ARIMA、协整分析 |
| [arch](https://github.com/bashtage/arch) | Python | GARCH 模型、自助法、单位根检验 |
| [Prophet](https://github.com/facebook/prophet) | Python | 适用于商业场景、包含季节性的预测（对收益率预测通常用处不大） |
| [tsfresh](https://github.com/blue-yonder/tsfresh) | Python | 自动提取时间序列特征 |

<a id="storage--compute"></a>
## 存储与计算

| 项目 | 语言 | 适用场景…… |
|---|---|---|
| ⭐ [DuckDB](https://github.com/duckdb/duckdb) | C++ | 在笔记本电脑上快速查询 parquet 文件中的数据 |
| [ArcticDB](https://github.com/man-group/ArcticDB) | C++ / Python | 高性能、带版本管理的时间序列存储（Man Group） |
| [Polars](https://github.com/pola-rs/polars) | Rust / Python | 处理大型数据集时，速度更快的 DataFrame 引擎 |
| [Ray](https://github.com/ray-project/ray) / [Dask](https://github.com/dask/dask) | Python | 并行执行大规模参数扫描 |

<a id="visualisation"></a>
## 可视化

| 项目 | 语言 | 适用场景…… |
|---|---|---|
| [mplfinance](https://github.com/matplotlib/mplfinance) | Python | 使用 matplotlib 绘制 K 线图 |
| [Plotly](https://github.com/plotly/plotly.py) | Python | 交互式图表与仪表盘 |
| [Lightweight Charts](https://github.com/tradingview/lightweight-charts) | JS | 在自己的 Web 应用中使用 TradingView 风格的图表 |
| [Streamlit](https://github.com/streamlit/streamlit) | Python | 几分钟内将研究脚本变成仪表盘 |

<a id="ai-trading-agents"></a>
## AI 交易代理

| 项目 | 适用场景…… |
|---|---|
| [TradingAgents](https://github.com/TauricResearch/TradingAgents) | 研究多代理交易团队（分析师、研究员、交易员、风控） |
| [ai-hedge-fund](https://github.com/virattt/ai-hedge-fund) | 了解不同投资者角色的代理如何展开辩论（仅供学习） |

更多开源代理基金、机器人和完整量化技术栈（含许可证与活跃度评级）：**[hft.md/open-hf](https://hft.md/open-hf/)**。

[![向 ChatGPT 提问](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E6%88%91%E6%AD%A3%E5%9C%A8%E9%80%89%E6%8B%A9%E4%B8%80%E4%B8%AAPython%E5%9B%9E%E6%B5%8B%E6%A1%86%E6%9E%B6%E3%80%82%E8%AF%B7%E6%AF%94%E8%BE%83backtesting.py%E3%80%81vectorbt%E3%80%81bt%E3%80%81Backtrader%E3%80%81Zipline-reloaded%E3%80%81LEAN%E5%92%8CNautilusTrader%E5%9C%A8%E4%BB%A5%E4%B8%8B%E6%96%B9%E9%9D%A2%E7%9A%84%E8%A1%A8%E7%8E%B0%EF%BC%9A%E5%AD%A6%E4%B9%A0%E6%9B%B2%E7%BA%BF%E3%80%81%E9%80%9F%E5%BA%A6%E3%80%81%E5%A4%9A%E8%B5%84%E4%BA%A7%E6%94%AF%E6%8C%81%E3%80%81%E5%AE%9E%E7%9B%98%E4%BA%A4%E6%98%93%E6%B5%81%E7%A8%8B%E3%80%81%E7%BB%B4%E6%8A%A4%E7%8A%B6%E6%80%81%E5%92%8C%E6%9C%80%E4%BD%B3%E4%BD%BF%E7%94%A8%E5%9C%BA%E6%99%AF%E3%80%82%E8%AF%B7%E5%88%86%E5%88%AB%E4%B8%BA%E5%88%9D%E5%AD%A6%E8%80%85%E3%80%81%E5%9B%A0%E5%AD%90%E7%A0%94%E7%A9%B6%E5%92%8C%E5%8A%A0%E5%AF%86%E8%B4%A7%E5%B8%81%E5%AE%9E%E7%9B%98%E4%BA%A4%E6%98%93%E6%8E%A8%E8%8D%90%E4%B8%80%E4%B8%AA%E6%A1%86%E6%9E%B6%E3%80%82%E8%AF%B7%E6%B3%A8%E6%84%8F%EF%BC%8C%E7%BB%B4%E6%8A%A4%E7%8A%B6%E6%80%81%E5%8F%AF%E8%83%BD%E5%B7%B2%E7%BB%8F%E5%8F%98%E5%8C%96%EF%BC%8C%E5%B9%B6%E5%91%8A%E8%AF%89%E6%88%91%E5%A6%82%E4%BD%95%E6%A0%B8%E5%AE%9E%E3%80%82)

> [!TIP]
> **喜欢这些内容吗？** 我几乎每天都会在 𝕏 上发布一个免费的量化 / AI 交易资源。  
> [![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 在 **[hft.md](https://hft.md)** 上用 3D 学数学

---

<div align="center">

**[🗺️ 学习路线图](../learning-map/README.md)** · **[🏠 首页](../README.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 用 ChatGPT 进行交易](../chatgpt/README.md)**

[![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>由 <a href="https://x.com/waveking1314">@waveking1314</a> 制作 · 在 <a href="https://hft.md">hft.md</a> 学习数学 · 仅供教育用途，不构成投资建议</sub>

</div>
