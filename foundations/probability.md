<sub>[基础](README.md)</sub>

<a id="-probability-for-traders"></a>
# 🎲 交易者的概率

交易就是在不确定中反复下注。概率就是描述这件事的语言。

---

<a id="bayes-theorem"></a>
## 贝叶斯定理

**直觉：** 新证据出现时更新你的判断，更新的幅度取决于：如果你原本是错的，这个证据会有多「意外」。

P(A | B) = P(B | A) · P(A) / P(B)

**交易者为什么要关心：** 一个「有效」的回测是证据，但如果你测试的想法里有 95% 毫无价值，那么通过测试的那些大多数仍然毫无价值（这就是基准概率问题）。贝叶斯也是预测市场交易、以及在数据公布后更新预测的基础。

**算例：** 20 个策略想法里有 1 个有真实优势。你的测试让真实优势有 80% 的概率通过，让假优势有 10% 的概率通过。如果一个策略通过了测试，它是真实优势的概率是 0.05·0.8 / (0.05·0.8 + 0.95·0.1) ≈ **30%**。大多数「胜出」的回测仍然是假阳性。

📘 [第 01 课 · 贝叶斯（3D）](https://hft.md/learn/bayes/) · [条件概率](https://hft.md/formulas/probability/conditional-probability/) · [贝叶斯公式](https://hft.md/formulas/probability/bayes-theorem/)

[![Ask ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-10A37F?style=flat-square&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E7%94%A8%E4%B8%80%E4%B8%AA%E4%BE%8B%E5%AD%90%E8%AE%B2%E8%A7%A3%E8%B4%9D%E5%8F%B6%E6%96%AF%E5%AE%9A%E7%90%86%EF%BC%9A%E6%B5%8B%E8%AF%95%E4%BA%A4%E6%98%93%E7%AD%96%E7%95%A5%E6%97%B6%EF%BC%8C%E5%8F%AA%E6%9C%89%205%25%20%E7%9A%84%E6%83%B3%E6%B3%95%E6%9C%89%E7%9C%9F%E5%AE%9E%E4%BC%98%E5%8A%BF%E3%80%82%E7%84%B6%E5%90%8E%E7%BB%99%E6%88%91%203%20%E9%81%93%E5%85%B3%E4%BA%8E%E4%BA%A4%E6%98%93%E4%B8%AD%E5%9F%BA%E5%87%86%E6%A6%82%E7%8E%87%E7%9A%84%E7%BB%83%E4%B9%A0%E9%A2%98%EF%BC%8C%E4%B8%80%E6%AC%A1%E4%B8%80%E9%81%93%E3%80%82)

---

<a id="expected-value"></a>
## 期望值

**直觉：** 每次下注的长期平均结果。

E[X] = Σ pᵢ · xᵢ

**交易者为什么要关心：** 胜率 40% 的交易，如果盈利是亏损的 3 倍，也可以很好；胜率 90% 的交易，如果那 10% 的亏损巨大，也可能很糟。永远要算**扣除成本后**的期望值。

**算例：** 40% 的时候赚 300 美元，60% 的时候亏 100 美元，每笔交易成本 10 美元，那么 EV = 0.4·300 − 0.6·100 − 10 = **+50 美元**。

📘 [第 02 课 · 期望值](https://hft.md/learn/expectation/) · [期望的线性性](https://hft.md/formulas/probability/linearity-of-expectation/) · [盈亏平衡胜率](https://hft.md/formulas/mental-math/breakeven-win-rate/)

---

<a id="variance-and-volatility"></a>
## 方差和波动率

**直觉：** 方差衡量结果围绕平均值的分散程度；波动率（σ）是它的平方根，单位和收益相同。

Var(X) = E[(X − μ)²],  σ_annual ≈ σ_daily · √252

**交易者为什么要关心：** 波动率是默认的风险单位。它决定仓位大小、夏普比率和期权价格。而且因为 σ 随 √时间 增长，短期结果主要由噪声主导。

📘 [第 03 课 · 方差](https://hft.md/learn/variance/) · [和的方差](https://hft.md/formulas/probability/variance-of-sum/) · [波动率缩放](https://hft.md/formulas/time-series/volatility-scaling/)

---

<a id="distributions-and-fat-tails"></a>
## 分布和肥尾

**直觉：** 分布描述每种结果出现的可能性有多大。市场收益看起来大致呈钟形，但有**肥尾**：极端行情出现的频率远高于正态分布的预测。

**交易者为什么要关心：** 按正态分布，标普 500 单日下跌 20%（1987 年 10 月）基本上不可能发生。但它发生了。假设正态的风险模型会低估崩盘；要用[预期损失](https://hft.md/formulas/risk/expected-shortfall/)、压力测试和仓位限制。

📘 [第 04 课 · 分布](https://hft.md/learn/distributions/) · [正态分布](https://hft.md/formulas/distributions/normal-distribution/) · [对数正态](https://hft.md/formulas/distributions/log-normal/) · [Student-t](https://hft.md/formulas/distributions/student-t/)

[![Ask ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-10A37F?style=flat-square&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E7%94%A8%20Python%20%E4%B8%8B%E8%BD%BD%20SPY%2020%20%E5%B9%B4%E7%9A%84%E6%97%A5%E6%94%B6%E7%9B%8A%EF%BC%8C%E6%8B%9F%E5%90%88%E6%AD%A3%E6%80%81%E5%88%86%E5%B8%83%EF%BC%8C%E6%AF%94%E8%BE%83%E6%AD%A3%E6%80%81%E5%88%86%E5%B8%83%E9%A2%84%E6%B5%8B%E7%9A%84%E8%B6%85%E8%BF%87%204%20%E4%B8%AA%E6%A0%87%E5%87%86%E5%B7%AE%E7%9A%84%E5%A4%A9%E6%95%B0%E4%B8%8E%E5%AE%9E%E9%99%85%E5%8F%91%E7%94%9F%E7%9A%84%E5%A4%A9%E6%95%B0%E3%80%82%E8%A7%A3%E9%87%8A%E8%BF%99%E5%AF%B9%E9%A3%8E%E9%99%A9%E7%AE%A1%E7%90%86%E6%84%8F%E5%91%B3%E7%9D%80%E4%BB%80%E4%B9%88%E3%80%82)

---

<a id="correlation"></a>
## 相关性

**直觉：** 两个东西是否倾向于一起动？+1 = 完全同步，0 = 无关，−1 = 反向。

ρ = Cov(X, Y) / (σₓ · σᵧ)

**交易者为什么要关心：** 只有相关性低时分散投资才有效，而**崩盘时相关性会跳向 1**，恰恰是你最需要分散的时候。配对交易、风险平价和离散度交易，本质上都是相关性交易。

📘 [第 05 课 · 相关性](https://hft.md/learn/correlation/) · [协方差](https://hft.md/formulas/probability/covariance/) · [组合方差](https://hft.md/formulas/risk/portfolio-variance/)

---

<a id="practice"></a>
## 练习

- 🎯 真实面试题：[hft.md 题库](https://hft.md/questions/)
- 🧠 心算练习：[hft.md 心算公式](https://hft.md/formulas/mental-math/)

[![Ask ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E7%BB%99%E6%88%91%208%20%E9%81%93%E9%87%8F%E5%8C%96%E4%BA%A4%E6%98%93%E9%9D%A2%E8%AF%95%E5%B8%B8%E8%80%83%E7%9A%84%E6%A6%82%E7%8E%87%E8%84%91%E7%AD%8B%E6%80%A5%E8%BD%AC%E5%BC%AF%EF%BC%88%E9%AA%B0%E5%AD%90%E3%80%81%E7%A1%AC%E5%B8%81%E3%80%81%E6%9C%9F%E6%9C%9B%E5%80%BC%E3%80%81%E6%9D%A1%E4%BB%B6%E6%A6%82%E7%8E%87%EF%BC%89%EF%BC%8C%E4%BB%8E%E6%98%93%E5%88%B0%E9%9A%BE%E3%80%82%E4%B8%80%E6%AC%A1%E4%B8%80%E9%81%93%EF%BC%9B%E6%88%91%E5%8D%A1%E4%BD%8F%E6%97%B6%E7%BB%99%E6%8F%90%E7%A4%BA%EF%BC%8C%E7%84%B6%E5%90%8E%E7%BB%99%E5%87%BA%E5%AE%8C%E6%95%B4%E8%A7%A3%E7%AD%94%E5%92%8C%E7%9B%B4%E8%A7%89%E3%80%82)

**下一页：** [📊 统计 →](statistics.md)

> [!TIP]
> **觉得有用？** 我几乎每天都会在 𝕏 上发布新的免费量化 / AI 交易资源。  
> [![Follow @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 3D 数学课在 **[hft.md](https://hft.md)**

---

<div align="center">

**[🗺️ 学习地图](../learning-map/README.md)** · **[🏠 首页](../README.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 用 ChatGPT 做交易](../chatgpt/README.md)**

[![Follow @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>整理维护 <a href="https://x.com/waveking1314">@waveking1314</a> · 数学课在 <a href="https://hft.md">hft.md</a> · 仅供学习，不构成投资建议</sub>

</div>
