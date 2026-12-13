<a id="-glossary"></a>
# 📖 术语表

用大白话解释的定义。📘 链接会打开 [hft.md](https://hft.md/formulas/) 上对应的交互式公式。

**跳转：** [A–C](#ac) · [D–G](#dg) · [H–L](#hl) · [M–O](#mo) · [P–R](#pr) · [S–T](#st) · [U–Z](#uz)

<a id="ac"></a>
## A–C

- **逆向选择（Adverse selection）**：和比你知道得更多的人交易；做市的主要成本。
- **Alpha**：市场或已知因子的敞口解释不了的那部分收益，也就是「本事」那部分。 📘 [CAPM](https://hft.md/formulas/risk/capm/)
- **AMM（自动做市商）**：按公式（比如 x·y = k）报价的智能合约。见 [DeFi 与 AMM](onchain/defi-and-amms.md)。
- **年化（Annualise）**：换算成一年的数字：收益 × 252（交易日），波动率 × √252。加密货币用 365。
- **套利（Arbitrage）**：利用价差获利，（理想情况下）没有风险。真正的套利很少见，而且很快消失。
- **ATR（平均真实波幅）**：包含跳空在内的典型日内波幅；用于止损和定仓位。
- **回测（Backtest）**：在历史数据上模拟一个策略。见 [回测](backtesting/README.md)。
- **反向市场（Backwardation）**：期货比现货便宜，或远月合约比近月合约便宜。见 [商品 Carry](strategies/commodities/commodity-term-structure.md)。
- **基差（Basis）**：期货或永续合约与现货之间的价差。
- **基点（bp）**：0.01%。10 bps = 0.1%。
- **贝叶斯定理（Bayes' theorem）**：如何根据证据更新自己的判断。 📘 [贝叶斯](https://hft.md/formulas/probability/bayes-theorem/)
- **贝塔（Beta）**：一个资产跟随市场波动的程度。 📘 [贝塔](https://hft.md/formulas/risk/beta/)
- **买价 / 卖价（Bid / ask）**：买家愿意出的最高价 / 卖家愿意接受的最低价。 📘 [价差](https://hft.md/formulas/market-making/bid-ask-spread/)
- **Black–Scholes**：经典的期权定价模型。 📘 [看涨期权](https://hft.md/formulas/options/black-scholes-call/)
- **Calmar 比率**：年化收益 ÷ 最大回撤的幅度。
- **Carry**：价格不变时你也能赚到的收益（利差、展期收益、资金费）。见 [外汇 Carry](strategies/currencies/fx-carry.md)。
- **协整（Cointegration）**：两个价格各自会游走，但长期被绑在一起；是[配对交易](strategies/equities/pairs-trading.md)的基础。
- **正向市场（Contango）**：期货高于现货，或远月合约高于近月合约；对不断换月的多头来说成本很高。
- **相关性（Correlation）**：衡量共同变动的指标，范围从 −1 到 +1。 📘 [相关性](https://hft.md/formulas/probability/correlation/)
- **横截面（Cross-sectional）**：在同一时间比较很多资产（排名后挑选）。与时间序列相对。
- **CTA**：商品交易顾问，通常指做趋势跟踪的期货基金。

<a id="dg"></a>
## D–G

- **数据窥探（Data snooping）**：在同一份数据上测试太多想法，从而「发现」规律。见 [回测陷阱](backtesting/pitfalls.md#5-data-snooping--p-hacking)。
- **Delta**：标的资产每变动 1 美元，期权价格变动多少。 📘 [Delta](https://hft.md/formulas/options/delta/)
- **分散投资（Diversification）**：把不完全相关的押注组合起来降低风险。 📘 [分散投资](https://hft.md/formulas/risk/diversification/)
- **回撤（Drawdown）**：从前一个高点下跌的幅度。 📘 [最大回撤](https://hft.md/formulas/risk/max-drawdown/)
- **优势（Edge）**：扣除成本后仍可重复获得的正期望值。
- **期望收益（Expectancy）**：每笔交易的平均利润 = 胜率 × 平均盈利 − 败率 × 平均亏损。 📘 [盈亏平衡胜率](https://hft.md/formulas/mental-math/breakeven-win-rate/)
- **预期损失（Expected shortfall，CVaR）**：最差的 x% 情况下的平均亏损。 📘 [ES](https://hft.md/formulas/risk/expected-shortfall/)
- **期望值（Expected value）**：长期平均结果。 📘 [EV](https://hft.md/formulas/probability/expected-value/)
- **EWMA**：指数加权移动平均；越近的数据权重越大。 📘 [EWMA 波动率](https://hft.md/formulas/time-series/ewma-volatility/)
- **因子（Factor）**：驱动很多资产收益的共同因素（市场、价值、动量、规模……）。
- **肥尾（Fat tails）**：极端波动发生的频率高于正态分布的预测。
- **资金费率（Funding rate）**：永续合约里多空双方之间定期支付的费用。见 [资金费率基差](strategies/crypto/funding-rate-basis.md)。
- **Gamma**：Delta 变化的速度。 📘 [Gamma](https://hft.md/formulas/options/gamma/)
- **GARCH**：一种波动率模型，波动率取决于近期的冲击和过去的波动率。 📘 [GARCH](https://hft.md/formulas/time-series/garch/)
- **毛 / 净（Gross / net）**：扣除成本之前 / 之后。

<a id="hl"></a>
## H–L

- **半衰期（Half-life）**：均值回归的缺口缩小一半所需的时间。 📘 [半衰期](https://hft.md/formulas/time-series/mean-reversion-half-life/)
- **对冲比率（Hedge ratio）**：每持有 1 单位 A，需要做空多少单位 B 才能对冲掉某种风险。
- **HFT**：高频交易；持仓时间从毫秒到几分钟的策略。 📘 [第 21 课](https://hft.md/learn/hft/)
- **胜率（Hit rate）**：盈利交易的百分比。不看盈亏比就没有意义。
- **留出样本（Hold-out，样本外）**：留在一边、不用于设计策略的数据。
- **无常损失（Impermanent loss）**：价格变动时，AMM 流动性提供者相比单纯持有所遭受的损失。
- **执行缺口（Implementation shortfall）**：决策价与实际成交价之间的差距。 📘 [IS](https://hft.md/formulas/market-making/implementation-shortfall/)
- **隐含波动率（Implied volatility）**：能让期权模型价格等于市场价格的那个波动率。 📘 [IV](https://hft.md/formulas/options/implied-volatility/)
- **Kelly 准则（Kelly criterion）**：让资金增长最快的下注规模。见 [Kelly](risk/kelly.md)。 📘 [Kelly](https://hft.md/formulas/risk/kelly-criterion/)
- **杠杆（Leverage）**：敞口大于你的本金。
- **限价单 / 市价单（Limit order / market order）**：只在你指定的价格或更好的价格成交 / 立刻按当前最优价格成交。
- **强平（Liquidation）**：保证金耗尽时杠杆仓位被强制平仓；加密永续合约会自动强平。
- **流动性（Liquidity）**：你能多轻松地交易较大规模而不推动价格。
- **对数收益（Log return）**：ln(Pₜ/Pₜ₋₁)。可以在时间上直接相加。 📘 [收益](https://hft.md/formulas/time-series/simple-vs-log-returns/)
- **未来函数（Look-ahead bias）**：使用了当时还拿不到的信息。见 [回测陷阱](backtesting/pitfalls.md#1-look-ahead-bias)。

<a id="mo"></a>
## M–O

- **市场冲击（Market impact）**：你自己的交易会把价格推动多少。 📘 [平方根冲击](https://hft.md/formulas/market-making/square-root-impact/)
- **做市（Market making）**：同时报出买价和卖价来赚取价差。见 [做市](strategies/market-microstructure/market-making.md)。
- **均值回归（Mean reversion）**：一个量回到平均值附近的倾向。
- **MEV**：通过安排区块链交易顺序获得的利润。见 [DeFi 与 AMM](onchain/defi-and-amms.md#mev-maximal-extractable-value)。
- **微观价格（Microprice）**：根据订单簿失衡调整过的中间价。 📘 [微观价格](https://hft.md/formulas/market-making/microprice/)
- **动量（Momentum）**：近期赢家继续赢下去的倾向。见 [动量](strategies/equities/cross-sectional-momentum.md)。
- **订单簿（Order book）**：所有挂着的买入和卖出限价单的列表。
- **过拟合（Overfitting）**：拟合了噪声的模型。 📘 [偏差与方差](https://hft.md/formulas/regression/bias-variance/)

<a id="pr"></a>
## P–R

- **模拟交易（Paper trading）**：用实时数据、模拟资金进行交易。
- **PCA**：找出能解释大部分共同变动的少数几个因子。 📘 [PCA](https://hft.md/formulas/regression/pca/)
- **永续合约（Perpetual swap，perp）**：没有到期日的期货合约，靠资金费让价格贴近现货。
- **时点数据（Point-in-time data）**：每个历史日期上当时实际能知道的数据。
- **仓位管理（Position sizing）**：决定交易多少。见 [仓位](risk/position-sizing.md)。 📘 [仓位管理](https://hft.md/formulas/risk/position-sizing/)
- **p 值（p-value）**：如果其实没有真实效应，出现至少这么极端的结果的概率。 📘 [p 值](https://hft.md/formulas/statistics/p-value/)
- **R 倍数（R-multiple）**：交易盈亏除以所承担的风险（1R = 初始风险）。
- **再平衡（Rebalance）**：把权重调回目标值。
- **市场状态（Regime）**：行为相对稳定的一种市场环境（比如低利率、高通胀）。
- **破产风险（Risk of ruin）**：亏到无法继续交易的概率。 📘 [破产风险](https://hft.md/formulas/risk/risk-of-ruin/)
- **风险平价（Risk parity）**：给资产分配权重，让每个资产贡献相同的风险。见 [风险平价](strategies/multi-asset/risk-parity.md)。
- **风险溢价（Risk premium）**：为承担别人想回避的风险而获得的额外预期收益。

<a id="st"></a>
## S–T

- **夏普比率（Sharpe ratio）**：单位波动率对应的收益。 📘 [夏普](https://hft.md/formulas/risk/sharpe-ratio/)
- **偏度（Skewness）**：收益分布的不对称程度；负偏度 = 偶尔出现巨大亏损。
- **滑点（Slippage）**：预期成交价与实际成交价之间的差距。
- **Sortino 比率**：类似夏普，但只惩罚下行波动。 📘 [Sortino](https://hft.md/formulas/risk/sortino-ratio/)
- **价差（Spread）**：卖价减买价；或者两个相关资产之间的价格差。
- **平稳性（Stationarity）**：统计特性不随时间改变。
- **统计套利（Stat arb）**：大量小规模的均值回归押注，并对冲掉共同因子。
- **幸存者偏差（Survivorship bias）**：只在存活下来的资产上测试。见 [回测陷阱](backtesting/pitfalls.md#2-survivorship-bias)。
- **t 统计量（t-statistic）**：估计值 ÷ 它的标准误；对策略来说 ≈ 夏普 × √年数。 📘 [t 统计量](https://hft.md/formulas/statistics/t-statistic/)
- **Theta**：每过一天，期权损失的价值。 📘 [Theta](https://hft.md/formulas/options/theta/)
- **时间序列动量（Time-series momentum）**：资产自身过去的收益能预测它未来的收益。见 [TSMOM](strategies/multi-asset/time-series-momentum.md)。
- **换手率（Turnover）**：每个周期里组合被交易的比例；决定成本高低。

<a id="uz"></a>
## U–Z

- **标的池（Universe）**：策略可以交易的资产集合。
- **VaR（风险价值）**：在 x% 的置信度下不会超过的亏损。 📘 [VaR](https://hft.md/formulas/risk/value-at-risk/)
- **Vega**：期权价格对隐含波动率的敏感度。 📘 [Vega](https://hft.md/formulas/options/vega/)
- **波动率（Volatility）**：收益的标准差，默认的风险度量。 📘 [波动率缩放](https://hft.md/formulas/time-series/volatility-scaling/)
- **波动率目标（Volatility targeting）**：调整敞口以保持风险不变。见 [波动率目标](strategies/multi-asset/volatility-targeting.md)。
- **VWAP**：成交量加权平均价；既是基准，也是一种执行算法。 📘 [VWAP](https://hft.md/formulas/market-making/vwap/)
- **滚动前进（Walk-forward）**：反复在过去的数据上优化，再在紧接着的、没见过的时段上测试。
- **Z 分数（Z-score）**：一个值离均值有多少个标准差。 📘 [Z 分数](https://hft.md/formulas/distributions/z-score/)

[![Ask ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E8%80%83%E6%88%91%E9%87%8F%E5%8C%96%E4%BA%A4%E6%98%93%E8%AF%8D%E6%B1%87%E3%80%82%E6%8C%91%2010%20%E4%B8%AA%E6%9C%AF%E8%AF%AD%EF%BC%88%E5%A4%8F%E6%99%AE%E6%AF%94%E7%8E%87%E3%80%81%E5%9B%9E%E6%92%A4%E3%80%81alpha%E3%80%81beta%E3%80%81%E6%9C%9F%E8%B4%A7%E5%8D%87%E6%B0%B4%E3%80%81%E8%B5%84%E9%87%91%E8%B4%B9%E7%8E%87%E3%80%81%E5%89%8D%E8%A7%86%E5%81%8F%E5%B7%AE%E3%80%81Kelly%E3%80%81%E9%9A%90%E5%90%AB%E6%B3%A2%E5%8A%A8%E7%8E%87%E3%80%81%E6%8D%A2%E6%89%8B%E7%8E%87%EF%BC%89%EF%BC%8C%E4%B8%80%E6%AC%A1%E4%B8%80%E4%B8%AA%EF%BC%8C%E8%AE%A9%E6%88%91%E7%94%A8%E8%87%AA%E5%B7%B1%E7%9A%84%E8%AF%9D%E5%AE%9A%E4%B9%89%EF%BC%8C%E7%84%B6%E5%90%8E%E7%BA%A0%E6%AD%A3%E5%B9%B6%E5%AE%8C%E5%96%84%E6%88%91%E7%9A%84%E5%AE%9A%E4%B9%89%E3%80%82)

> [!TIP]
> **觉得有用？** 我几乎每天都会在 𝕏 上发布新的免费量化 / AI 交易资源。  
> [![Follow @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 3D 数学课在 **[hft.md](https://hft.md)**

---

<div align="center">

**[🗺️ 学习地图](learning-map/README.md)** · **[🏠 首页](README.md)** · **[📈 策略](strategies/README.md)** · **[🤖 用 ChatGPT 做交易](chatgpt/README.md)**

[![Follow @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>整理维护 <a href="https://x.com/waveking1314">@waveking1314</a> · 数学课在 <a href="https://hft.md">hft.md</a> · 仅供学习，不构成投资建议</sub>


</div>
