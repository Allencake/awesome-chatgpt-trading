<sub>[基础](README.md)</sub>

<a id="-time-series-for-traders"></a>
# ⏱️ 交易者的时间序列

价格是时间上的一串序列，几乎所有量化概念都在讨论今天和昨天之间的关系。

---

<a id="returns-simple-vs-log"></a>
## 收益：简单收益 vs 对数收益

- 简单收益：rₜ = Pₜ / Pₜ₋₁ − 1（在组合里可以跨**资产**相加）
- 对数收益：ln(Pₜ / Pₜ₋₁)（可以跨**时间**相加）

做组合计算用简单收益，做复利或统计用对数收益。永远用**复权**价格（处理拆股、分红）。

📘 [简单收益 vs 对数收益](https://hft.md/formulas/time-series/simple-vs-log-returns/) · [对数收益近似](https://hft.md/formulas/mental-math/log-return-approx/)

<a id="random-walks"></a>
## 随机游走

如果价格是纯粹的随机游走，过去的走势对未来的走势没有任何指示，大多数交易规则都只是噪声。每个策略其实都在声称：价格在某个特定方面**不是**完美的随机游走。

📘 [随机游走（3D）](https://hft.md/formulas/time-series/random-walk/)

<a id="autocorrelation-momentum-vs-mean-reversion"></a>
## 自相关：动量 vs 均值回归

自相关 = 一个序列和它自身过去之间的相关性。

- 在某个时间尺度上**正**自相关，说明趋势会延续，对应[动量](../strategies/multi-asset/time-series-momentum.md)
- **负**自相关，说明走势会反转，对应[反转](../strategies/equities/short-term-reversal.md)、[配对](../strategies/equities/pairs-trading.md)

📘 [自相关](https://hft.md/formulas/time-series/autocorrelation/) · [AR(1)](https://hft.md/formulas/time-series/ar1/)

<a id="mean-reversion-and-half-life"></a>
## 均值回归和半衰期

对于遵循 sₜ = φ·sₜ₋₁ + ε 的价差，**半衰期**（缺口缩小一半所需的时间）是 ln(0.5) / ln(φ)。它告诉你一笔配对交易大概要多久；如果半衰期比你能持有的时间还长，就别做。

📘 [均值回归半衰期](https://hft.md/formulas/time-series/mean-reversion-half-life/)


[![Ask ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-10A37F?style=flat-square&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E5%86%99%E4%B8%80%E6%AE%B5%20Python%EF%BC%9A%E8%BE%93%E5%85%A5%E4%B8%A4%E4%B8%AA%E4%BB%B7%E6%A0%BC%E5%BA%8F%E5%88%97%EF%BC%8C%E7%94%A8%E6%BB%9A%E5%8A%A8%E5%AF%B9%E5%86%B2%E6%AF%94%E7%8E%87%E6%9E%84%E9%80%A0%E5%AF%B9%E6%95%B0%E4%BB%B7%E6%A0%BC%E4%BB%B7%E5%B7%AE%EF%BC%8C%E7%94%A8%20ADF%20%E6%A3%80%E9%AA%8C%E5%AE%83%E6%98%AF%E5%90%A6%E5%B9%B3%E7%A8%B3%EF%BC%8C%E4%BC%B0%E8%AE%A1%20AR%281%29%20%E7%B3%BB%E6%95%B0%E5%92%8C%E5%8D%8A%E8%A1%B0%E6%9C%9F%EF%BC%8C%E5%B9%B6%E7%94%A8%E5%A4%A7%E7%99%BD%E8%AF%9D%E5%91%8A%E8%AF%89%E6%88%91%E5%AE%83%E8%83%BD%E4%B8%8D%E8%83%BD%E4%BD%9C%E4%B8%BA%E9%85%8D%E5%AF%B9%E6%9D%A5%E4%BA%A4%E6%98%93%E3%80%82)

<a id="volatility-clustering"></a>
## 波动率聚集

平静跟着平静，剧烈跟着剧烈。所以近期波动率能预测不久之后的波动率，这是[波动率目标](../strategies/multi-asset/volatility-targeting.md)和大多数仓位管理方法的基础。

- **EWMA 波动率：** σ²ₜ = λ·σ²ₜ₋₁ + (1 − λ)·r²ₜ₋₁（RiskMetrics 用 λ = 0.94）
- **GARCH(1,1)：** 额外加入一个长期平均波动率，估计值会向它回归

📘 [EWMA 波动率](https://hft.md/formulas/time-series/ewma-volatility/) · [GARCH](https://hft.md/formulas/time-series/garch/) · [波动率缩放](https://hft.md/formulas/time-series/volatility-scaling/)

<a id="stationarity"></a>
## 平稳性

大多数统计方法都假设过程不随时间改变。价格不是平稳的；收益大致是；价差可能是也可能不是。市场还会切换**状态**（低利率和高利率时代、小数化前后）。一个状态下得到的结果不一定能延续到另一个状态。


[![Ask ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E4%BB%A5%E4%BA%A4%E6%98%93%E8%80%85%E7%9A%84%E8%A7%92%E5%BA%A6%E7%BB%99%E6%88%91%E8%AE%B2%E5%B9%B3%E7%A8%B3%E6%80%A7%E3%80%81%E5%B8%82%E5%9C%BA%E7%8A%B6%E6%80%81%E5%92%8C%E7%BB%93%E6%9E%84%E6%80%A7%E7%AA%81%E5%8F%98%EF%BC%8C%E5%B9%B6%E4%B8%BE%203%20%E4%B8%AA%E5%8E%86%E5%8F%B2%E4%B8%8A%E5%9B%A0%E4%B8%BA%E5%B8%82%E5%9C%BA%E7%8A%B6%E6%80%81%E6%94%B9%E5%8F%98%E8%80%8C%E5%A4%B1%E6%95%88%E7%9A%84%E7%AD%96%E7%95%A5%E4%BE%8B%E5%AD%90%E3%80%82%E7%84%B6%E5%90%8E%E7%BB%99%E6%88%91%E4%B8%80%E6%AE%B5%20Python%EF%BC%8C%E7%94%A8%E6%9D%A5%E6%A3%80%E6%B5%8B%E7%AD%96%E7%95%A5%E6%94%B6%E7%9B%8A%E4%B8%AD%E7%9A%84%E7%BB%93%E6%9E%84%E6%80%A7%E7%AA%81%E5%8F%98%E3%80%82)

---

**下一页：** [🤖 机器学习 →](machine-learning.md)

> [!TIP]
> **觉得有用？** 我几乎每天都会在 𝕏 上发布新的免费量化 / AI 交易资源。  
> [![Follow @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 3D 数学课在 **[hft.md](https://hft.md)**

---

<div align="center">

**[🗺️ 学习地图](../learning-map/README.md)** · **[🏠 首页](../README.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 用 ChatGPT 做交易](../chatgpt/README.md)**

[![Follow @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>整理维护 <a href="https://x.com/waveking1314">@waveking1314</a> · 数学课在 <a href="https://hft.md">hft.md</a> · 仅供学习，不构成投资建议</sub>

</div>
