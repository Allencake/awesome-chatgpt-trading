<a id="-foundations"></a>
# 🧮 基础

本仓库每个策略背后的数学，用交易者而不是数学家的方式讲清楚。每一页都会给你**直觉**、**最关键的那个公式**、**交易者为什么要关心**、指向 **[hft.md](https://hft.md) 交互式 3D 版本**的链接，以及一个用来练习的 **Ask ChatGPT** 按钮。

| 页面 | 内容 | 交互式 |
|---|---|---|
| [🎲 概率](probability.md) | 贝叶斯、期望值、方差、肥尾、相关性 | [hft.md 第 1–5 课](https://hft.md/learn/) |
| [📊 统计](statistics.md) | 大数定律与中心极限定理、置信区间、t 统计量、回归、多重检验 | [第 6–7、10 课](https://hft.md/learn/) |
| [⏱️ 时间序列](time-series.md) | 收益、自相关、均值回归、波动率聚集、GARCH | [时间序列公式](https://hft.md/formulas/time-series/) |
| [🤖 机器学习](machine-learning.md) | 过拟合、偏差与方差、正则化、PCA、正确的验证 | [第 8–12 课](https://hft.md/learn/) |
| [🎢 期权数学](options-math.md) | 收益结构、Black–Scholes、希腊字母、隐含波动率 | [期权公式](https://hft.md/formulas/options/) |

> [!TIP]
> 更喜欢看书？hft.md 的 **[量化书架](https://hft.md/quant-books/)** 收录了 216 本数学和量化书，按阅读地图排列。你甚至可以用一个链接把整个书架交给 ChatGPT：**[hft.md/books/llms](https://hft.md/books/llms/)**。


[![Ask ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E6%88%91%E6%83%B3%E5%AD%A6%E9%87%8F%E5%8C%96%E4%BA%A4%E6%98%93%E9%9C%80%E8%A6%81%E7%9A%84%E6%95%B0%E5%AD%A6%E3%80%82%E9%97%AE%E6%88%91%205%20%E4%B8%AA%E8%AF%8A%E6%96%AD%E9%97%AE%E9%A2%98%EF%BC%88%E4%B8%80%E6%AC%A1%E4%B8%80%E4%B8%AA%EF%BC%89%EF%BC%8C%E8%A6%86%E7%9B%96%E4%BB%A3%E6%95%B0%E3%80%81%E6%A6%82%E7%8E%87%E3%80%81%E7%BB%9F%E8%AE%A1%E3%80%81%E7%BA%BF%E6%80%A7%E4%BB%A3%E6%95%B0%E5%92%8C%E5%BE%AE%E7%A7%AF%E5%88%86%E3%80%82%E6%A0%B9%E6%8D%AE%E6%88%91%E7%9A%84%E5%9B%9E%E7%AD%94%EF%BC%8C%E6%98%8E%E7%A1%AE%E5%91%8A%E8%AF%89%E6%88%91%E5%93%AA%E4%BA%9B%E4%B8%BB%E9%A2%98%E5%8F%AF%E4%BB%A5%E8%B7%B3%E8%BF%87%E3%80%81%E5%93%AA%E4%BA%9B%E5%BF%85%E9%A1%BB%E5%85%88%E5%AD%A6%EF%BC%8C%E5%B9%B6%E7%BB%99%E6%88%91%E4%B8%80%E4%BB%BD%203%20%E5%91%A8%E8%AE%A1%E5%88%92%E3%80%82)

<a id="the-cheat-sheet"></a>
## 速查表

| 概念 | 公式 | 一句话含义 |
|---|---|---|
| 期望值 | E[X] = Σ pᵢ·xᵢ | 把这个赌局永远重复下去的平均结果 |
| 方差 | Var(X) = E[(X − μ)²] | 结果有多分散 |
| 波动率缩放 | σ_T = σ_daily · √T | 风险随时间的平方根增长 |
| 夏普比率 | (平均收益 − 无风险利率) / 波动率 | 单位风险对应的收益 |
| 策略的 t 统计量 | ≈ 夏普 × √年数 | 你能多确定这个优势不是运气 |
| 相关性 | ρ = Cov(X,Y) / (σₓσᵧ) | 两个东西是否一起动？（−1 到 +1） |
| 组合方差（2 个资产） | w₁²σ₁² + w₂²σ₂² + 2w₁w₂ρσ₁σ₂ | 为什么分散投资有效 |
| 贝塔 | Cov(股票, 市场) / Var(市场) | 对市场的敏感度 |
| Kelly 比例 | f* = 优势 / 赔率 = p − q/b | 让资金增长最快的下注规模（实际用一半） |
| 亏损回本 | 需要的涨幅 = 1/(1 − 亏损) − 1 | 亏 50% 需要涨 100% 才能回本 |

全部都有实时 3D 模型：**[hft.md/formulas](https://hft.md/formulas/)**

> [!TIP]
> **觉得有用？** 我几乎每天都会在 𝕏 上发布新的免费量化 / AI 交易资源。  
> [![Follow @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 3D 数学课在 **[hft.md](https://hft.md)**

---

<div align="center">

**[🗺️ 学习地图](../learning-map/README.md)** · **[🏠 首页](../README.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 用 ChatGPT 做交易](../chatgpt/README.md)**

[![Follow @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>整理维护 <a href="https://x.com/waveking1314">@waveking1314</a> · 数学课在 <a href="https://hft.md">hft.md</a> · 仅供学习，不构成投资建议</sub>

</div>
