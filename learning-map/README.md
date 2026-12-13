<a id="-the-learning-map"></a>
# 🗺️ 学习路线图

从零基础到安全运行策略的七个阶段。每个阶段都会列出**要学什么**、**去哪里学**（本仓库 + [hft.md](https://hft.md) 上的免费 3D 课程）、**帮助你更快学习的 ChatGPT 提示词**，以及**检查点**，让你知道何时可以继续。

> [!TIP]
> 时间紧张？按 **[30 天计划](30-day-plan.md)** 学习：每天专注一小时。

```mermaid
flowchart TD
    S0[阶段 0 · 入门] --> S1[阶段 1 · 数学]
    S1 --> S2[阶段 2 · 市场与数据]
    S2 --> S3[阶段 3 · 策略]
    S3 --> S4[阶段 4 · 回测]
    S4 --> S5[阶段 5 · 风险与仓位]
    S5 --> S6[阶段 6 · Codex 研究工作台]
    S6 --> S7[阶段 7 · 模拟 → 实盘]
    S1 -.-> IP[🎯 面试准备]
    S3 -.-> OC[🪙 链上量化]
```

| 阶段 | 时间 | 学完后你将能够…… |
|---|---|---|
| [0 · 入门](#stage-0--orientation-day-1) | 1 天 | 说明什么是系统化交易，什么不是 |
| [1 · 数学](#stage-1--the-maths-you-actually-need-weeks-12) | 2 周 | 运用期望值、方差、相关性和回归进行分析 |
| [2 · 市场与数据](#stage-2--markets-and-data-week-3) | 1 周 | 加载价格、计算收益率、避开常见数据陷阱 |
| [3 · 策略](#stage-3--strategies-weeks-45) | 2 周 | 说明主要策略类型及其可能盈利的原因 |
| [4 · 回测](#stage-4--backtesting-without-lying-week-6) | 1 周 | 运行不欺骗自己的回测 |
| [5 · 风险与仓位](#stage-5--risk-and-position-sizing-week-7) | 1 周 | 设置仓位，避免一段糟糕的连败就让你出局 |
| [6 · Codex 研究工作台](#stage-6--your-codex-research-desk-week-8) | 1 周 | 使用 Codex 将想法转化为经过测试的规格 |
| [7 · 模拟 → 实盘](#stage-7--paper-trading-then-small-and-live-ongoing) | 持续进行 | 在风控措施下进行模拟交易，然后用小仓位开始实盘 |

---

<a id="stage-0--orientation-day-1"></a>
## 阶段 0 · 入门（第 1 天）

**目标：**先理解这场游戏，再学习如何出招。

- 系统化交易 = 把规则写下来并严格执行，而不是凭感觉交易。
- “优势”（edge）是扣除成本后仍然存在、可重复的小优势。大多数已发表的优势都没有看起来那么大。
- 初期最大的风险是**自欺**（糟糕的回测）和**仓位过大**（爆仓），而不是选错策略。

**阅读：**[策略类型概览](../strategies/README.md#families-at-a-glance) · [回测的 12 个陷阱](../backtesting/pitfalls.md)（略读）· [术语表](../glossary.md)

[![询问 ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E6%88%91%E6%98%AF%E9%87%8F%E5%8C%96%E4%BA%A4%E6%98%93%E6%96%B0%E6%89%8B%E3%80%82%E8%AF%B7%E7%94%A8%E4%B8%8D%E8%B6%85%E8%BF%87%20600%20%E5%AD%97%E8%AF%B4%E6%98%8E%EF%BC%9A%E4%BB%80%E4%B9%88%E6%98%AF%E7%B3%BB%E7%BB%9F%E5%8C%96%E4%BA%A4%E6%98%93%E3%80%81%E2%80%9C%E4%BC%98%E5%8A%BF%E2%80%9D%EF%BC%88edge%EF%BC%89%E6%98%AF%E4%BB%80%E4%B9%88%E3%80%81%E4%B8%BA%E4%BB%80%E4%B9%88%E5%A4%A7%E5%A4%9A%E6%95%B0%E6%95%A3%E6%88%B7%E4%BA%A4%E6%98%93%E8%80%85%E4%BC%9A%E4%BA%8F%E9%92%B1%EF%BC%8C%E4%BB%A5%E5%8F%8A%E8%83%BD%E9%95%BF%E6%9C%9F%E5%9D%9A%E6%8C%81%E5%B9%B6%E9%80%90%E6%B8%90%E5%8F%98%E5%BE%97%E5%87%BA%E8%89%B2%E7%9A%84%E4%BA%BA%E6%9C%80%E9%87%8D%E8%A6%81%E7%9A%84%205%20%E4%B8%AA%E4%B9%A0%E6%83%AF%E3%80%82%E8%AF%B7%E7%94%A8%E9%80%9A%E4%BF%97%E8%AF%AD%E8%A8%80%EF%BC%8C%E5%B9%B6%E6%89%93%E4%B8%80%E4%B8%AA%E6%AF%94%E6%96%B9%E3%80%82)

✅ **检查点：**你能用两句话解释，为什么回测中年化收益达到 40% 的策略，实盘时很可能无法达到年化 40%。

---

<a id="stage-1--the-maths-you-actually-need-weeks-12"></a>
## 阶段 1 · 真正需要的数学（第 1–2 周）

**目标：**建立概率和统计直觉，而不是拿到数学学位。

| 主题 | 在这里阅读 | 互动课程（hft.md） |
|---|---|---|
| 贝叶斯定理 | [概率](../foundations/probability.md#bayes-theorem) | [课程 01](https://hft.md/learn/bayes/) |
| 期望值 | [概率](../foundations/probability.md#expected-value) | [课程 02](https://hft.md/learn/expectation/) |
| 方差与波动率 | [概率](../foundations/probability.md#variance-and-volatility) | [课程 03](https://hft.md/learn/variance/) |
| 分布与肥尾 | [概率](../foundations/probability.md#distributions-and-fat-tails) | [课程 04](https://hft.md/learn/distributions/) |
| 相关性 | [概率](../foundations/probability.md#correlation) | [课程 05](https://hft.md/learn/correlation/) |
| 大数定律与中心极限定理 | [统计学](../foundations/statistics.md#law-of-large-numbers-and-the-clt) | [课程 06](https://hft.md/learn/lln-clt/) |
| 置信区间与 t 统计量 | [统计学](../foundations/statistics.md#confidence-intervals-and-t-statistics) | [课程 07](https://hft.md/learn/confidence-intervals/) |
| 回归 | [统计学](../foundations/statistics.md#regression) | [课程 10](https://hft.md/learn/regression/) |

可选进阶内容：[时间序列](../foundations/time-series.md) · [机器学习](../foundations/machine-learning.md) · [期权数学](../foundations/options-math.md) · [3D 展示的全部 94 个公式](https://hft.md/formulas/)

[![询问 ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E8%AF%B7%E5%81%9A%E6%88%91%E7%9A%84%E4%BA%A4%E6%98%93%E6%A6%82%E7%8E%87%E5%AF%BC%E5%B8%88%E3%80%82%E7%BB%99%E6%88%91%2010%20%E9%81%93%E7%94%B1%E6%B5%85%E5%85%A5%E6%B7%B1%E7%9A%84%E7%AE%80%E7%9F%AD%E9%A2%98%E7%9B%AE%EF%BC%8C%E4%BB%8E%E6%8A%9B%E7%A1%AC%E5%B8%81%E9%80%90%E6%AD%A5%E8%AE%B2%E5%88%B0%E8%80%83%E8%99%91%E6%88%90%E6%9C%AC%E5%90%8E%E7%9A%84%E4%BA%A4%E6%98%93%E6%9C%9F%E6%9C%9B%E5%80%BC%EF%BC%8C%E5%86%8D%E5%88%B0%E4%B8%A4%E4%B8%AA%E7%9B%B8%E5%85%B3%E8%B5%84%E4%BA%A7%E7%BB%84%E6%88%90%E7%9A%84%E6%8A%95%E8%B5%84%E7%BB%84%E5%90%88%E6%96%B9%E5%B7%AE%E3%80%82%E6%AF%8F%E6%AC%A1%E5%8F%AA%E5%87%BA%E4%B8%80%E9%81%93%E9%A2%98%EF%BC%8C%E7%AD%89%E6%88%91%E5%9B%9E%E7%AD%94%E5%90%8E%EF%BC%8C%E5%86%8D%E8%A7%A3%E9%87%8A%E8%A7%A3%E6%B3%95%E5%92%8C%E5%85%B6%E4%B8%AD%E7%9A%84%E4%BA%A4%E6%98%93%E7%9B%B4%E8%A7%89%E3%80%82)

✅ **检查点：**你能计算一笔赌注的期望值，解释波动率为何按 √时间缩放，并说明 t 统计量为 1.0 和 3.0 分别意味着什么。

---

<a id="stage-2--markets-and-data-week-3"></a>
## 阶段 2 · 市场与数据（第 3 周）

**目标：**了解交易品种，并将干净的数据载入 Python。

- 交易品种：股票、ETF、期货、期权、外汇、永续合约。弄清楚你实际买入的是什么。
- 简单收益率与对数收益率、复权价格、拆股和股息（[hft.md 公式](https://hft.md/formulas/time-series/simple-vs-log-returns/)）
- 免费数据：[数据源](../tools/data-sources.md) · 券商/API：[券商与 API](../tools/brokers-and-apis.md)
- 配置 Python：[code/README.md](../code/README.md)

[![询问 ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E8%AF%B7%E7%94%A8%20yfinance%20%E5%92%8C%20pandas%20%E5%86%99%E4%B8%80%E4%B8%AA%E9%80%82%E5%90%88%E5%88%9D%E5%AD%A6%E8%80%85%E7%9A%84%20Python%20%E8%84%9A%E6%9C%AC%EF%BC%8C%E4%B8%8B%E8%BD%BD%20SPY%E3%80%81TLT%20%E5%92%8C%20GLD%20%E8%BF%87%E5%8E%BB%2010%20%E5%B9%B4%E7%9A%84%E6%97%A5%E4%BB%B7%E6%A0%BC%EF%BC%8C%E8%AE%A1%E7%AE%97%E6%97%A5%E7%AE%80%E5%8D%95%E6%94%B6%E7%9B%8A%E7%8E%87%E5%92%8C%E5%AF%B9%E6%95%B0%E6%94%B6%E7%9B%8A%E7%8E%87%E3%80%81%E5%B9%B4%E5%8C%96%E6%B3%A2%E5%8A%A8%E7%8E%87%E3%80%81%E7%9B%B8%E5%85%B3%E7%9F%A9%E9%98%B5%EF%BC%8C%E4%BB%A5%E5%8F%8A%E6%AF%8F%E4%B8%AA%E8%B5%84%E4%BA%A7%E7%9A%84%E6%9C%80%E5%A4%A7%E5%9B%9E%E6%92%A4%EF%BC%8C%E5%B9%B6%E6%89%93%E5%8D%B0%E6%95%B4%E6%B4%81%E7%9A%84%E8%A1%A8%E6%A0%BC%E3%80%82%E8%AF%B7%E5%9C%A8%E6%B3%A8%E9%87%8A%E4%B8%AD%E8%A7%A3%E9%87%8A%E6%AF%8F%E4%B8%80%E8%A1%8C%E3%80%82%E7%84%B6%E5%90%8E%E5%88%97%E5%87%BA%E6%88%91%E9%9C%80%E8%A6%81%E7%95%99%E6%84%8F%E7%9A%84%205%20%E4%B8%AA%E6%95%B0%E6%8D%AE%E9%99%B7%E9%98%B1%EF%BC%88%E5%A4%8D%E6%9D%83%E3%80%81%E7%BC%BA%E5%8F%A3%E3%80%81%E7%94%9F%E5%AD%98%E8%80%85%E5%81%8F%E5%B7%AE%E7%AD%89%EF%BC%89%E3%80%82)

✅ **检查点：**你能下载价格，计算收益率、波动率、相关性和回撤；你也知道为什么使用未复权价格会破坏回测。

---

<a id="stage-3--strategies-weeks-45"></a>
## 阶段 3 · 策略（第 4–5 周）

**目标：**理解策略*为何*能盈利，而不只是*做什么*。

先学习以下六种策略（它们涵盖了大多数策略类型）：

1. [时间序列动量](../strategies/multi-asset/time-series-momentum.md)：趋势
2. [横截面动量](../strategies/equities/cross-sectional-momentum.md)：相对强度
3. [价值](../strategies/equities/value-book-to-market.md)：低估
4. [低波动率](../strategies/equities/low-volatility.md)：防御性
5. [外汇套息](../strategies/currencies/fx-carry.md)：套息 / 崩盘风险
6. [配对交易](../strategies/equities/pairs-trading.md)：相对价值

然后浏览[完整的 44 种策略库](../strategies/README.md)。凡是标有 ✅ 的策略，都运行一下代码。

[![询问 ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E8%AF%B7%E8%A7%A3%E9%87%8A%E9%A3%8E%E9%99%A9%E6%BA%A2%E4%BB%B7%E7%AD%96%E7%95%A5%EF%BC%88%E5%9B%A0%E6%89%BF%E6%8B%85%E9%A3%8E%E9%99%A9%E8%80%8C%E8%8E%B7%E5%BE%97%E6%8A%A5%E9%85%AC%EF%BC%89%E3%80%81%E8%A1%8C%E4%B8%BA%E5%BC%82%E5%B8%B8%EF%BC%88%E5%88%A9%E7%94%A8%E4%BB%96%E4%BA%BA%E7%9A%84%E9%94%99%E8%AF%AF%EF%BC%89%E5%92%8C%E7%BB%93%E6%9E%84%E6%80%A7%E4%BC%98%E5%8A%BF%EF%BC%88%E5%9B%A0%E6%8F%90%E4%BE%9B%E6%B5%81%E5%8A%A8%E6%80%A7%E7%AD%89%E6%9C%8D%E5%8A%A1%E8%80%8C%E8%8E%B7%E5%BE%97%E6%8A%A5%E9%85%AC%EF%BC%89%E4%B9%8B%E9%97%B4%E7%9A%84%E5%8C%BA%E5%88%AB%E3%80%82%E8%AF%B7%E5%88%86%E5%88%AB%E7%BB%99%E5%87%BA%E9%87%8F%E5%8C%96%E4%BA%A4%E6%98%93%E4%B8%AD%E7%9A%84%203%20%E4%B8%AA%E4%BE%8B%E5%AD%90%EF%BC%8C%E5%B9%B6%E8%AF%B4%E6%98%8E%E6%AF%8F%E4%B8%AA%E4%BC%98%E5%8A%BF%E5%8F%AF%E8%83%BD%E5%9B%A0%E4%BD%95%E6%B6%88%E5%A4%B1%E3%80%82)

✅ **检查点：**对于任意策略页面，你都能说出交易对手是谁，以及对方为什么愿意亏钱。

---

<a id="stage-4--backtesting-without-lying-week-6"></a>
## 阶段 4 · 不说谎的回测（第 6 周）

**目标：**得到一份你敢相信并愿意用自己的钱验证的回测。

- 阅读：[12 个陷阱](../backtesting/pitfalls.md) → [指标](../backtesting/metrics.md) → [运行前检查清单](../backtesting/checklist.md)
- 运行：`python code/strategies/momentum_cross_sectional.py --synthetic`，然后尝试用随机数据测试一个策略。如果结果看起来很好，那肯定有问题。
- 数学：[课程 09 · 偏差–方差](https://hft.md/learn/bias-variance/)（了解过拟合为何发生）
- Codex：本仓库中的 `backtest` 和 `critique` 技能（输入 `$backtest` 或 `$critique`；参见 [chatgpt/README.md](../chatgpt/README.md)）

[![询问 ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E6%88%91%E4%BC%9A%E8%B4%B4%E5%87%BA%E5%9B%9E%E6%B5%8B%E7%BB%93%E6%9E%9C%E5%92%8C%E4%BB%A3%E7%A0%81%E3%80%82%E8%AF%B7%E4%BB%A5%E9%87%8F%E5%8C%96%E5%9F%BA%E9%87%91%E4%B8%A5%E8%8B%9B%E5%AE%A1%E6%9F%A5%E5%91%98%E7%9A%84%E8%BA%AB%E4%BB%BD%E8%BF%9B%E8%A1%8C%E6%A3%80%E6%9F%A5%EF%BC%8C%E9%87%8D%E7%82%B9%E6%89%BE%E5%87%BA%E5%89%8D%E8%A7%86%E5%81%8F%E5%B7%AE%E3%80%81%E7%94%9F%E5%AD%98%E8%80%85%E5%81%8F%E5%B7%AE%E3%80%81%E4%B8%8D%E7%8E%B0%E5%AE%9E%E7%9A%84%E6%88%90%E4%BA%A4%E3%80%81%E9%81%97%E6%BC%8F%E7%9A%84%E6%88%90%E6%9C%AC%E3%80%81%E6%95%B0%E6%8D%AE%E7%AA%A5%E6%8E%A2%E5%92%8C%E6%A0%B7%E6%9C%AC%E8%BF%87%E7%9F%AD%E7%AD%89%E9%97%AE%E9%A2%98%E3%80%82%E8%AF%B7%E7%BB%99%E5%87%BA%E7%BB%93%E8%AE%BA%EF%BC%88%E9%80%9A%E8%BF%87%20%2F%20%E4%BF%AE%E6%94%B9%20%2F%20%E6%8B%92%E7%BB%9D%EF%BC%89%EF%BC%8C%E5%B9%B6%E5%91%8A%E8%AF%89%E6%88%91%E6%8E%A5%E4%B8%8B%E6%9D%A5%E5%BF%85%E9%A1%BB%E8%BF%90%E8%A1%8C%E7%9A%84%203%20%E9%A1%B9%E6%B5%8B%E8%AF%95%E3%80%82%E7%AD%89%E6%88%91%E8%B4%B4%E5%87%BA%E5%86%85%E5%AE%B9%E3%80%82)

✅ **检查点：**你能列出回测会说谎的 8 种方式，而且自己的回测采用下一根 bar 执行、计入成本并留出样本外数据。

---

<a id="stage-5--risk-and-position-sizing-week-7"></a>
## 阶段 5 · 风险与仓位管理（第 7 周）

**目标：**先活下来。收益可以以后再谈。

- 阅读：[仓位管理](../risk/position-sizing.md) · [Kelly 准则](../risk/kelly.md) · [回撤与崩盘](../risk/drawdowns-and-crashes.md)
- 数学：[课程 20 · Kelly](https://hft.md/learn/kelly/) · [破产风险](https://hft.md/formulas/risk/risk-of-ruin/) · [顶尖基金如何熬过崩盘](https://hft.md/crash/)
- 运行：`python code/strategies/volatility_targeting.py --synthetic`

[![询问 ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E6%88%91%E7%9A%84%E8%B4%A6%E6%88%B7%E6%9C%89%2010%2C000%20%E7%BE%8E%E5%85%83%E3%80%82%E8%AF%B7%E9%80%9A%E8%BF%87%E4%B8%80%E4%B8%AA%E5%AE%8C%E6%95%B4%E7%9A%84%E6%95%B0%E5%AD%97%E7%A4%BA%E4%BE%8B%EF%BC%8C%E6%95%99%E6%88%91%E5%9B%BA%E5%AE%9A%E6%AF%94%E4%BE%8B%E4%BB%93%E4%BD%8D%E6%B3%95%E3%80%81%E5%9F%BA%E4%BA%8E%E6%B3%A2%E5%8A%A8%E7%8E%87%E7%9A%84%E4%BB%93%E4%BD%8D%E6%B3%95%E5%92%8C%E5%8D%8A%20Kelly%20%E4%BB%93%E4%BD%8D%E6%B3%95%E3%80%82%E7%A4%BA%E4%BE%8B%E7%AD%96%E7%95%A5%E8%83%9C%E7%8E%87%E4%B8%BA%2055%25%EF%BC%8C%E5%B9%B3%E5%9D%87%E7%9B%88%E5%88%A9%201.2R%EF%BC%8C%E5%B9%B3%E5%9D%87%E4%BA%8F%E6%8D%9F%201R%E3%80%82%E8%AF%B7%E5%B1%95%E7%A4%BA%E6%AF%8F%E7%A7%8D%E6%96%B9%E6%B3%95%E4%B8%8B%E5%87%BA%E7%8E%B0%2030%25%20%E5%9B%9E%E6%92%A4%E7%9A%84%E9%A3%8E%E9%99%A9%EF%BC%8C%E5%B9%B6%E4%B8%BA%E5%88%9D%E5%AD%A6%E8%80%85%E6%8E%A8%E8%8D%90%E4%B8%80%E4%B8%AA%E7%A8%B3%E5%A6%A5%E7%9A%84%E9%BB%98%E8%AE%A4%E6%96%B9%E6%A1%88%E3%80%82)

✅ **检查点：**下单前你就知道每笔交易、每天和账户整体的最大亏损是多少，也明白为什么全 Kelly 过于激进。

---

<a id="stage-6--your-codex-research-desk-week-8"></a>
## 阶段 6 · 你的 Codex 研究工作台（第 8 周）

**目标：**把 Codex 当作研究助手，同时避免它给你造成损失。

- [Codex 入门](../chatgpt/getting-started.md) → [工作流](../chatgpt/workflows.md) → [提示词](../chatgpt/prompts.md)
- 添加数据/券商工具：[MCP 服务器、技能与代理](../chatgpt/mcp-skills-agents.md)（[quants.md](https://quants.md/mcps/) 上列出的 MCP 服务器也能在 Codex 中使用）
- 连接任何券商**之前**先安装风控措施：[风控措施](../chatgpt/guardrails.md)
- 将 [AGENTS.md 模板](../chatgpt/templates/AGENTS.md)放进你的项目

**▶ 在 Codex 中运行**（`git clone` 后，在仓库目录中执行）：

```bash
codex "阅读 chatgpt/workflows.md。然后带我完成工作流 1（从想法到规格），针对 SPY、TLT 和 GLD 上的一个简单趋势跟踪想法。每次只问我一个问题，将规格写入 my-strategy-spec.md，然后在新文件中使用 code/qtlib.py 实现并运行回测。"
```

✅ **检查点：**你已在 Codex 中把一句话的想法变成书面规格、一份带样本外数据的回测，以及一份质疑性审查。

---

<a id="stage-7--paper-trading-then-small-and-live-ongoing"></a>
## 阶段 7 · 模拟交易，然后小仓位实盘（持续进行）

**目标：**以较低代价发现回测与现实之间的差距。

- 至少进行几周模拟交易（或完成 30 笔以上交易）。将成交和滑点与回测假设进行比较。
- 记录交易日志：[100 条可直接复制的提示词](../chatgpt/prompts.md)中的日志提示词可以帮你建立并复盘交易日志。
- 用小到不会影响情绪的仓位开始实盘。只有实盘表现与模拟交易一致时才扩大仓位。
- 在代码中保留安全检查：仅模拟交易开关、最大下单量，以及每笔订单的审计日志。参见[风控措施](../chatgpt/guardrails.md)。

[![询问 ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E8%AF%B7%E4%B8%BA%E7%B3%BB%E7%BB%9F%E5%8C%96%E7%AD%96%E7%95%A5%E5%86%99%E4%B8%80%E4%BB%BD%E4%BB%8E%E6%A8%A1%E6%8B%9F%E4%BA%A4%E6%98%93%E5%88%B0%E5%AE%9E%E7%9B%98%E7%9A%84%E6%99%8B%E7%BA%A7%E6%A3%80%E6%9F%A5%E6%B8%85%E5%8D%95%EF%BC%9A%E6%A8%A1%E6%8B%9F%E4%BA%A4%E6%98%93%E6%9C%9F%E9%97%B4%E8%A6%81%E8%A1%A1%E9%87%8F%E4%BB%80%E4%B9%88%E3%80%81%E6%9C%80%E5%B0%8F%E6%A0%B7%E6%9C%AC%E9%87%8F%E6%98%AF%E5%A4%9A%E5%B0%91%E3%80%81%E7%9B%B8%E8%BE%83%E5%9B%9E%E6%B5%8B%E5%93%AA%E4%BA%9B%E5%B7%AE%E5%BC%82%E5%8F%AF%E4%BB%A5%E6%8E%A5%E5%8F%97%E3%80%81%E5%81%9C%E6%9C%BA%E8%A7%84%E5%88%99%E6%98%AF%E4%BB%80%E4%B9%88%EF%BC%8C%E4%BB%A5%E5%8F%8A%E6%BB%A1%E8%B6%B3%E5%93%AA%E4%BA%9B%E7%A1%AE%E5%88%87%E6%9D%A1%E4%BB%B6%E5%90%8E%E6%88%91%E6%89%8D%E5%8F%AF%E4%BB%A5%E6%8A%8A%E4%BB%93%E4%BD%8D%E5%8A%A0%E5%80%8D%E3%80%82)

✅ **检查点：**你已在实盘前写好退出标准（何时停止策略）。

---

<a id="-side-quest-quant-interviews"></a>
## 🎯 支线任务：量化面试

准备应聘 Jane Street、Citadel、Optiver、HRT 或 SIG？→ **[面试准备](../interview-prep/README.md)**，以及 [hft.md 题库](https://hft.md/questions/)（含模拟器的 50 道真题）和 [Jane Street 资源清单](https://hft.md/jane-street/)。

<a id="-side-quest-on-chain-quant"></a>
## 🪙 支线任务：链上量化

熟悉加密货币？→ **[链上量化](../onchain/README.md)**：资金费率、基差、AMM、MEV、链上数据和预测市场。

> [!TIP]
> **喜欢这些内容吗？**我几乎每天都会在 𝕏 上分享新的免费量化 / AI 交易资源。  
> [![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 在 **[hft.md](https://hft.md)** 学 3D 数学

---

<div align="center">

**[🗺️ 学习路线图](../learning-map/README.md)** · **[🏠 首页](../README.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 用于交易的 ChatGPT](../chatgpt/README.md)**

[![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>由 <a href="https://x.com/waveking1314">@waveking1314</a> 制作 · 在 <a href="https://hft.md">hft.md</a> 学习数学 · 仅供教育用途，不构成投资建议</sub>


</div>
