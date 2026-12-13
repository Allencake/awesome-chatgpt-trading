<sub>[回测](README.md)</sub>

<a id="-the-12-backtesting-pitfalls"></a>
# ⚠️ 回测中的 12 个陷阱

每个陷阱都曾让某个策略在纸面上看起来表现出色，实盘却亏了钱。下面逐一说明：**它是什么**、**如何发现**以及**如何修复**。

---

<a id="1-look-ahead-bias"></a>
## 1. 前视偏差

**是什么：**使用当时尚不可得的信息：用今天的收盘价在今天收盘时交易、用全样本均值对信号归一化，或在财报公布前就使用其中的数据。

**如何发现：**权益曲线平滑得可疑；加入一天的延迟后，表现便大幅下滑。

**如何修复：**将信号向后移一根 bar（`weights.shift(1)`），所有统计量都用滚动窗口或扩展窗口计算，基本面数据按其报告延迟滞后使用。

<a id="2-survivorship-bias"></a>
## 2. 幸存者偏差

**是什么：**只在*今天*仍存在的资产上测试。破产或退市的公司，以及价格跌至零的币种，都会被悄悄排除。

**如何发现：**你的资产池是“当前标普 500 成分股”或“今天市值最大的 100 种币”。

**如何修复：**使用时点成分股列表和包含已退市资产的数据。如果做不到，至少要清楚你的结果偏乐观，以及大致高估了多少。

<a id="3-ignoring-transaction-costs"></a>
## 3. 忽略交易成本

**是什么：**假设可以按收盘价免费交易。

**如何修复：**每笔交易都计入佣金、半个买卖价差和滑点；做空时再加上借券费，使用杠杆或永续合约时计入资金费率。然后把成本估计**翻倍**，看看策略优势是否还在。高换手策略（[反转策略](../strategies/equities/short-term-reversal.md)）的成败往往取决于这一点。

<a id="4-unrealistic-fills-and-capacity"></a>
## 4. 不切实际的成交和容量假设

**是什么：**假设无论交易多少都能按报价成交，价格一碰到限价单就一定成交，或可以随意交易流动性差的股票。

**如何修复：**将交易规模限制在日成交量的一小部分，模拟[市场冲击](https://hft.md/formulas/market-making/square-root-impact/)，并假设只有当价格穿过限价单时，该订单才会成交。

<a id="5-data-snooping--p-hacking"></a>
## 5. 数据窥探 / p 值操纵

**是什么：**尝试多种变体（回看期、阈值、资产池），然后只报告表现最好的一种。尝试次数足够多时，噪声总会碰巧产生一个赢家。

**如何发现：**策略参数具体得不寻常（例如 37 天回看期、RSI 为 23）。

**如何修复：**先写下假设，记录尝试过的每个变体，将显著性门槛设为 t > 3 而不是 t > 2，并优先选用整数或默认参数。参见[多重检验](../foundations/statistics.md#multiple-testing-the-silent-killer)。

<a id="6-overfitting"></a>
## 6. 过拟合

**是什么：**模型过于灵活，以至于学会了特定样本中的噪声。这和数据窥探关系密切。

**如何修复：**减少参数、使用正则化、进行[滚动前向测试](../chatgpt/workflows.md)，并检查相邻参数取值下的表现（稳健的优势应形成平台，而不是尖峰）。📘 [偏差—方差课程](https://hft.md/learn/bias-variance/)

<a id="7-no-out-of-sample-test"></a>
## 7. 没有样本外测试

**是什么：**在同一份数据上调参和评估。

**如何修复：**将数据划分为训练集 → 验证集 → **完全未触碰的留出集**。留出集只看一次。本仓库中的脚本会自动打印留出集统计数据。

<a id="8-too-short-or-one-regime-samples"></a>
## 8. 样本过短或只涵盖一种市场状态

**是什么：**五年的牛市数据只能告诉你策略在牛市中的表现。

**如何修复：**至少纳入一次崩盘和一段横盘期；检查各子区间的统计数据；记住 t ≈ Sharpe × √年数。

<a id="9-bad-data"></a>
## 9. 数据质量差

**是什么：**拆股未复权、日期缺失、价格过时、错误报价，以及不同资产之间的时区不一致。

**如何修复：**绘制原始数据；检查是否有超过 30% 且次日反向回归的跳变；对齐时间戳；计算收益时使用复权价格。

<a id="10-ignoring-risk"></a>
## 10. 忽略风险

**是什么：**只看总收益。一个年化收益 30%、最大回撤 −70% 的策略，你未必能坚持持有。

**如何修复：**查看[最大回撤](https://hft.md/formulas/risk/max-drawdown/)、最差月份、水下时间和[预期损失](https://hft.md/formulas/risk/expected-shortfall/)。参见[绩效指标](metrics.md)。

<a id="11-hidden-leverage-and-beta"></a>
## 11. 隐藏的杠杆和 beta

**是什么：**看似“市场中性”的策略，实际暗中做多市场；或看起来出色的策略，其实只是持有 2 倍杠杆的指数敞口。

**如何修复：**用市场和常见因子对策略收益做回归；报告 [alpha 和 beta](../foundations/statistics.md#regression)。

<a id="12-assuming-the-past-repeats"></a>
## 12. 假设过去会重演

**是什么：**优势可能在公布后衰减、因交易拥挤而消失，或在市场结构变化后不复存在。

**如何修复：**说明优势为何存在，以及交易对手是谁；实盘前设好停用规则；预期实盘表现会低于回测。

---

<a id="the-fastest-sanity-test"></a>
## 最快的合理性检查

在**随机数据**上运行策略。本仓库中的每个脚本都支持 `--synthetic`。如果策略在噪声数据上看起来表现惊人，你的回测就有 bug（通常是第 1 条）。

[![向 ChatGPT 提问](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E8%BF%99%E9%87%8C%E6%9C%89%E4%B8%80%E4%BB%BD%E5%9B%9E%E6%B5%8B%E4%B8%AD12%E4%B8%AA%E9%99%B7%E9%98%B1%E7%9A%84%E6%B8%85%E5%8D%95%EF%BC%9A%E5%89%8D%E8%A7%86%E5%81%8F%E5%B7%AE%E3%80%81%E5%B9%B8%E5%AD%98%E8%80%85%E5%81%8F%E5%B7%AE%E3%80%81%E9%81%97%E6%BC%8F%E6%88%90%E6%9C%AC%E3%80%81%E4%B8%8D%E5%88%87%E5%AE%9E%E9%99%85%E7%9A%84%E6%88%90%E4%BA%A4%E3%80%81%E6%95%B0%E6%8D%AE%E7%AA%A5%E6%8E%A2%E3%80%81%E8%BF%87%E6%8B%9F%E5%90%88%E3%80%81%E6%B2%A1%E6%9C%89%E6%A0%B7%E6%9C%AC%E5%A4%96%E6%B5%8B%E8%AF%95%E3%80%81%E6%A0%B7%E6%9C%AC%E8%BF%87%E7%9F%AD%E3%80%81%E6%95%B0%E6%8D%AE%E8%B4%A8%E9%87%8F%E5%B7%AE%E3%80%81%E5%BF%BD%E7%95%A5%E9%A3%8E%E9%99%A9%E3%80%81%E9%9A%90%E8%97%8F%E6%9D%A0%E6%9D%86%E5%92%8C%20beta%EF%BC%8C%E4%BB%A5%E5%8F%8A%E5%81%87%E8%AE%BE%E8%BF%87%E5%8E%BB%E4%BC%9A%E9%87%8D%E6%BC%94%E3%80%82%E8%AF%B7%E4%B8%BA%E6%AF%8F%E4%B8%AA%E9%99%B7%E9%98%B1%E5%86%99%E4%B8%80%E4%B8%AA3%E8%A1%8C%E7%9A%84%20Python%20%E6%A3%80%E6%9F%A5%E6%88%96%E6%B5%8B%E8%AF%95%EF%BC%8C%E6%88%91%E5%8F%AF%E4%BB%A5%E6%8A%8A%E5%AE%83%E5%8A%A0%E5%88%B0%20pandas%20%E5%9B%9E%E6%B5%8B%E4%B8%AD%E7%94%A8%E6%9D%A5%E6%A3%80%E6%B5%8B%E9%97%AE%E9%A2%98%E3%80%82%E8%A6%81%E5%AE%9E%E7%94%A8%E3%80%82)

> [!TIP]
> **喜欢这份内容吗？** 我几乎每天都会在 𝕏 上发布一份免费的量化 / AI 交易资源。  
> [![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 3D 数学内容见 **[hft.md](https://hft.md)**

---

<div align="center">

**[🗺️ 学习路线图](../learning-map/README.md)** · **[🏠 首页](../README.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 用 ChatGPT 交易](../chatgpt/README.md)**

[![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>由 <a href="https://x.com/waveking1314">@waveking1314</a> 制作 · 在 <a href="https://hft.md">hft.md</a> 学习数学 · 仅供教育用途，不构成财务建议</sub>

</div>
