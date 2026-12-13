<sub>[回测](README.md)</sub>

<a id="-metrics-that-matter"></a>
# 📏 值得关注的指标

| 指标 | 公式 / 含义 | 需要了解 | 学习 |
|---|---|---|---|
| **CAGR** | (最终值 / 起始值)^(1/年数) − 1 | 不考虑风险。绝不能单独使用 | [复利增长](https://hft.md/formulas/mental-math/compound-growth/) |
| **波动率** | std(日收益率) × √252 | 默认的风险单位 | [波动率缩放](https://hft.md/formulas/time-series/volatility-scaling/) |
| **Sharpe ratio** | 平均超额收益 / 波动率（年化） | 0.5 尚可，1.0 很好，日频策略 > 2 则值得怀疑 | [Sharpe](https://hft.md/formulas/risk/sharpe-ratio/) |
| **Sortino ratio** | 类似 Sharpe，但只计算下行波动率 | 适用于收益分布偏斜的策略 | [Sortino](https://hft.md/formulas/risk/sortino-ratio/) |
| **t-stat** | ≈ Sharpe × √年数 | < 2 = 很可能只是运气 | [t 统计量](https://hft.md/formulas/statistics/t-statistic/) |
| **最大回撤** | 从峰值到谷底的最大跌幅 | 问问自己：我真的能扛过这段回撤吗？ | [最大回撤](https://hft.md/formulas/risk/max-drawdown/) |
| **水下时间** | 低于此前峰值的最长时间 | 从情绪上说，它往往比回撤深度更重要 | — |
| **Calmar ratio** | CAGR ÷ 最大回撤幅度 | 每承受一单位痛苦获得的回报 | — |
| **换手率** | 每年权重绝对变化之和 | 决定成本。换手率 10×、成本 10 bps = 每年 1% | — |
| **胜率与盈亏比** | 盈利交易占比、平均盈利 / 平均亏损 | 单独看没有意义；要结合起来计算期望值 | [盈亏平衡胜率](https://hft.md/formulas/mental-math/breakeven-win-rate/) |
| **Beta / alpha** | 对市场进行回归 | 这是策略能力，还是仅仅承担了市场风险？ | [Beta](https://hft.md/formulas/risk/beta/) · [CAPM](https://hft.md/formulas/risk/capm/) |
| **VaR / Expected shortfall** | 95/99% 尾部的损失；以及超过该阈值后的平均损失 | 面对肥尾分布时，ES 更好 | [VaR](https://hft.md/formulas/risk/value-at-risk/) · [ES](https://hft.md/formulas/risk/expected-shortfall/) |
| **偏度** | 收益的不对称性 | 负偏度 = 小幅盈利、偶尔巨亏（做空波动率、套利） | — |

<a id="reading-a-results-table"></a>
## 如何看结果表

[`code/`](../code/README.md) 中的脚本会打印类似下面的表格（数字仅供示例）：

```
                                 年数  CAGR %  Vol %  Sharpe  t-stat  最大回撤 %  胜率 %
策略（净值，全样本）              20.7    7.96  14.22    0.61    2.77   -37.40        51.0
策略（净值，最近 30%）             6.2    9.48  14.23    0.71    1.76   -27.00        53.2
策略（毛收益，全样本）            20.7    8.41  14.22    0.64    2.92   -36.90        51.0
基准（全样本）                    20.7    6.10  18.90    0.40    1.82   -55.20        52.4
```

需要问的问题：
1. **净收益**是否远低于**毛收益**？→ 对成本敏感。
2. **留出样本**的表现是否接近全样本？→ 如果差很多，很可能是过拟合。
3. **t-stat** 是否大于 2（最好达到 3）？→ 否则可能只是运气。
4. **回撤**是否在情绪和财务上都能承受？
5. 它在 Sharpe 上是否胜过**基准**，而不仅仅是 CAGR 更高？

[![向 ChatGPT 提问](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E6%88%91%E4%BC%9A%E8%B4%B4%E5%87%BA%E4%B8%80%E5%BC%A0%E5%9B%9E%E6%B5%8B%E7%BB%93%E6%9E%9C%E8%A1%A8%EF%BC%8C%E5%85%B6%E4%B8%AD%E5%8C%85%E5%90%AB%E5%85%A8%E6%A0%B7%E6%9C%AC%E3%80%8130%25%20%E7%95%99%E5%87%BA%E6%A0%B7%E6%9C%AC%E3%80%81%E6%AF%9B%E6%94%B6%E7%9B%8A%E5%92%8C%E5%9F%BA%E5%87%86%E7%9A%84%20CAGR%E3%80%81%E6%B3%A2%E5%8A%A8%E7%8E%87%E3%80%81Sharpe%E3%80%81t-stat%E3%80%81%E6%9C%80%E5%A4%A7%E5%9B%9E%E6%92%A4%E5%92%8C%E8%83%9C%E7%8E%87%E3%80%82%E8%AF%B7%E4%BD%A0%E4%BB%A5%E6%8A%95%E8%B5%84%E7%BB%8F%E7%90%86%E7%9A%84%E8%A7%86%E8%A7%92%E8%A7%A3%E8%AF%BB%EF%BC%9A%E8%BF%99%E4%B8%AA%E7%AD%96%E7%95%A5%E6%98%AF%E5%90%A6%E5%AF%B9%E6%88%90%E6%9C%AC%E6%95%8F%E6%84%9F%E3%80%81%E8%BF%87%E6%8B%9F%E5%90%88%E3%80%81%E5%85%B7%E6%9C%89%E7%BB%9F%E8%AE%A1%E6%84%8F%E4%B9%89%E3%80%81%E5%8F%AF%E6%89%BF%E5%8F%97%EF%BC%8C%E5%B9%B6%E4%B8%94%E4%BC%98%E4%BA%8E%E5%9F%BA%E5%87%86%EF%BC%9F%E6%9C%80%E5%90%8E%E7%94%A8%E4%B8%80%E5%8F%A5%E8%AF%9D%E7%BB%99%E5%87%BA%E7%BB%93%E8%AE%BA%E3%80%82%E7%AD%89%E6%88%91%E8%B4%B4%E5%87%BA%E8%A1%A8%E6%A0%BC%E3%80%82)

> [!TIP]
> **喜欢这些内容吗？** 我几乎每天都会在 𝕏 发布一份免费的量化 / AI 交易资源。  
> [![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 3D 数学内容见 **[hft.md](https://hft.md)**

---

<div align="center">

**[🗺️ 学习地图](../learning-map/README.md)** · **[🏠 首页](../README.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 用 ChatGPT 进行交易](../chatgpt/README.md)**

[![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>由 <a href="https://x.com/waveking1314">@waveking1314</a> 制作 · 在 <a href="https://hft.md">hft.md</a> 学习数学 · 仅供教育用途，不构成投资建议</sub>

</div>
