<sub>[基础](README.md)</sub>

<a id="-statistics-for-traders"></a>
# 📊 交易者的统计

统计告诉你，你的优势是真实的还是运气，以及需要多少数据才能知道答案。

---

<a id="law-of-large-numbers-and-the-clt"></a>
## 大数定律和中心极限定理

**大数定律：** 大量独立下注的平均值会收敛到期望值。一个月的好成绩几乎说明不了什么；几百笔交易才开始有说服力。

**中心极限定理：** 大量随机事物的平均值大致服从正态分布，这让我们可以在策略的平均收益周围建立置信区间。

📘 [第 06 课 · 大数定律与中心极限定理](https://hft.md/learn/lln-clt/) · [大数定律公式](https://hft.md/formulas/probability/law-of-large-numbers/) · [中心极限定理公式](https://hft.md/formulas/probability/central-limit-theorem/)

---

<a id="confidence-intervals-and-t-statistics"></a>
## 置信区间和 t 统计量

均值的标准误会随 √n 缩小：SE = σ / √n。

对一个以年计量的策略，有一条好用的经验法则：

> **t 统计量 ≈ 夏普比率 × √（年数）**

| 年化夏普 | 达到 t = 2 需要的年数 | 含义 |
|---|---|---|
| 2.0 | 1 | 强优势很快就能显现 |
| 1.0 | 4 | 一个好策略需要多年的证据 |
| 0.5 | 16 | 大多数已发表的因子都在这个水平 |
| 0.3 | 44 | 可能永远无法单凭数据证明它 |

所以「证明」一个优势所需的时间大约是 **(2 / 夏普)² 年**。t 统计量 2 只是最低门槛，测试了很多想法之后，门槛要**更高**（见下面的多重检验）。

📘 [第 07 课 · 置信区间](https://hft.md/learn/confidence-intervals/) · [标准误](https://hft.md/formulas/statistics/standard-error/) · [t 统计量](https://hft.md/formulas/statistics/t-statistic/) · [√n 法则](https://hft.md/formulas/statistics/sqrt-n-rule/) · [p 值](https://hft.md/formulas/statistics/p-value/)


[![Ask ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-10A37F?style=flat-square&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E6%88%91%E7%9A%84%E7%AD%96%E7%95%A5%E5%9C%A8%206%20%E5%B9%B4%E6%97%A5%E9%A2%91%E6%95%B0%E6%8D%AE%E4%B8%8A%E7%9A%84%E5%B9%B4%E5%8C%96%E5%A4%8F%E6%99%AE%E6%AF%94%E7%8E%87%E6%98%AF%200.8%E3%80%82%E7%AE%97%E5%87%BA%E5%AE%83%E7%9A%84%E8%BF%91%E4%BC%BC%20t%20%E7%BB%9F%E8%AE%A1%E9%87%8F%E3%80%81%E5%A4%8F%E6%99%AE%E6%AF%94%E7%8E%87%E7%9A%84%2095%25%20%E7%BD%AE%E4%BF%A1%E5%8C%BA%E9%97%B4%EF%BC%8C%E5%B9%B6%E8%A7%A3%E9%87%8A%E6%88%91%E6%98%AF%E5%90%A6%E5%BA%94%E8%AF%A5%E4%BF%A1%E4%BB%BB%E5%AE%83%E3%80%82%E7%84%B6%E5%90%8E%E8%A7%A3%E9%87%8A%EF%BC%9A%E5%A6%82%E6%9E%9C%E6%88%91%E5%9C%A8%E9%80%89%E4%B8%AD%E5%AE%83%E4%B9%8B%E5%89%8D%E6%B5%8B%E8%AF%95%E4%BA%86%2050%20%E4%B8%AA%E5%8F%98%E4%BD%93%EF%BC%8C%E7%AD%94%E6%A1%88%E4%BC%9A%E6%80%8E%E4%B9%88%E5%8F%98%E3%80%82)

---

<a id="multiple-testing-the-silent-killer"></a>
## 多重检验（无声的杀手）

测试 20 个随机策略，平均会有一个纯靠运气看起来「在 5% 水平上显著」。测试 1,000 组参数组合，最好的那组会看起来非常出色。这就是**数据窥探**，也是回测在实盘中失效的头号原因。

防范办法：
- 在看结果**之前**就定好假设，并写下来。
- 留出一段完全没碰过的**留出样本**，只看一次。
- 提高门槛：很多研究者认为，一个新因子需要 t > 3，而不是 t > 2。
- 把你尝试过的每一个变体都算进去并报告出来。

更多：[回测陷阱](../backtesting/pitfalls.md#5-data-snooping--p-hacking)

---

<a id="regression"></a>
## 回归

**直觉：** 找出最能用 X 解释 Y 的那条直线。在交易里，用来估计贝塔、对冲比率、因子暴露和 alpha。

y = α + β·x + ε

- **β（贝塔）：** 敏感度。股票对市场的贝塔，配对交易里的对冲比率。
- **α（alpha）：** 扣除各种暴露后剩下的部分。真正的「优势」会表现为正的 α，并且 t 统计量还不错。
- **R²：** 被解释的方差比例。

📘 [第 10 课 · 回归](https://hft.md/learn/regression/) · [OLS 斜率](https://hft.md/formulas/regression/ols-slope/) · [R²](https://hft.md/formulas/regression/r-squared/) · [第 13 课 · 计量经济学](https://hft.md/learn/econometrics/)


[![Ask ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-10A37F?style=flat-square&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E7%94%A8%20Python%20%E5%92%8C%20statsmodels%EF%BC%8C%E6%8A%8A%E6%88%91%E7%AD%96%E7%95%A5%E7%9A%84%E6%97%A5%E6%94%B6%E7%9B%8A%E5%AF%B9%E6%A0%87%E6%99%AE%20500%EF%BC%88SPY%EF%BC%89%E7%9A%84%E6%94%B6%E7%9B%8A%E5%81%9A%E5%9B%9E%E5%BD%92%EF%BC%8C%E6%8A%A5%E5%91%8A%20alpha%EF%BC%88%E5%B9%B4%E5%8C%96%EF%BC%89%E3%80%81beta%E3%80%81%E5%AE%83%E4%BB%AC%E7%9A%84%20t%20%E7%BB%9F%E8%AE%A1%E9%87%8F%E5%92%8C%20R%C2%B2%EF%BC%8C%E5%B9%B6%E7%94%A8%E5%A4%A7%E7%99%BD%E8%AF%9D%E8%A7%A3%E9%87%8A%E8%BF%99%E4%B8%AA%E7%AD%96%E7%95%A5%E6%98%AF%E6%9C%89%E7%9C%9F%E5%AE%9E%E7%9A%84%20alpha%EF%BC%8C%E8%BF%98%E6%98%AF%E5%8F%AA%E6%98%AF%E5%8A%A0%E4%BA%86%E6%9D%A0%E6%9D%86%E7%9A%84%E5%B8%82%E5%9C%BA%E6%9A%B4%E9%9C%B2%E3%80%82)

---

**下一页：** [⏱️ 时间序列 →](time-series.md)

> [!TIP]
> **觉得有用？** 我几乎每天都会在 𝕏 上发布新的免费量化 / AI 交易资源。  
> [![Follow @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 3D 数学课在 **[hft.md](https://hft.md)**

---

<div align="center">

**[🗺️ 学习地图](../learning-map/README.md)** · **[🏠 首页](../README.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 用 ChatGPT 做交易](../chatgpt/README.md)**

[![Follow @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>整理维护 <a href="https://x.com/waveking1314">@waveking1314</a> · 数学课在 <a href="https://hft.md">hft.md</a> · 仅供学习，不构成投资建议</sub>

</div>
