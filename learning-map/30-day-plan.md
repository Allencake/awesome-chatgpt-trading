<a id="-the-30-day-plan"></a>
# 📅 30 天学习计划

每天专注一小时。每天安排**一项阅读或观看内容**、**一项实践任务**，通常还会有**一个 Ask ChatGPT 按钮**，帮你更快上手。完成后勾选方框（fork 本仓库并编辑此文件，或复制到自己的笔记中）。

> [!NOTE]
> 落下进度了？直接往后学。保持节奏比追求完美更重要。完整参考请看[学习路线图](README.md)。

<a id="week-1--probability-intuition"></a>
## 第 1 周 · 概率直觉

- [ ] **第 1 天**：阅读[阶段 0](README.md#stage-0--orientation-day-1)。用一段话写下你为什么想学这些内容。
- [ ] **第 2 天**：[贝叶斯定理](https://hft.md/learn/bayes/)，见 hft.md。在 [hft.md 首页](https://hft.md)做“猜一猜”谜题。
- [ ] **第 3 天**：[期望值](https://hft.md/learn/expectation/)。[![Ask ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-10A37F?style=flat-square&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E8%AF%B7%E4%B8%80%E6%AC%A1%E4%B8%80%E9%81%93%E5%9C%B0%E7%BB%99%E6%88%91%E5%87%BA5%E9%81%93%E5%B8%A6%E6%9C%89%E4%BA%A4%E6%98%93%E8%83%8C%E6%99%AF%E7%9A%84%E6%9C%9F%E6%9C%9B%E5%80%BC%E9%97%AE%E9%A2%98%EF%BC%8C%E5%B9%B6%E8%AE%A1%E5%85%A5%E6%88%90%E6%9C%AC%E3%80%82%E6%AF%8F%E6%AC%A1%E9%83%BD%E7%AD%89%E6%88%91%E5%9B%9E%E7%AD%94%E3%80%82)
- [ ] **第 4 天**：[方差](https://hft.md/learn/variance/)以及[波动率为何随 √t 缩放](https://hft.md/formulas/time-series/volatility-scaling/)。
- [ ] **第 5 天**：[概率分布](https://hft.md/learn/distributions/)。阅读[肥尾](../foundations/probability.md#distributions-and-fat-tails)。
- [ ] **第 6 天**：[相关性](https://hft.md/learn/correlation/)。阅读[分散投资](https://hft.md/formulas/risk/diversification/)。
- [ ] **第 7 天**：复习。[![Ask ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-10A37F?style=flat-square&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E5%9B%B4%E7%BB%95%E4%BA%A4%E6%98%93%E4%B8%AD%E7%9A%84%E8%B4%9D%E5%8F%B6%E6%96%AF%E3%80%81%E6%9C%9F%E6%9C%9B%E5%80%BC%E3%80%81%E6%96%B9%E5%B7%AE%E3%80%81%E5%88%86%E5%B8%83%E5%92%8C%E7%9B%B8%E5%85%B3%E6%80%A7%EF%BC%8C%E4%BB%A5%E6%B7%B7%E5%90%88%E9%A2%98%E7%9A%84%E6%96%B9%E5%BC%8F%E8%80%83%E6%88%9110%E9%81%93%E9%A2%98%E3%80%82%E4%B8%80%E6%AC%A1%E4%B8%80%E9%A2%98%EF%BC%9B%E8%AE%B0%E5%BD%95%E5%BE%97%E5%88%86%E3%80%82)

<a id="week-2--statistics--python"></a>
## 第 2 周 · 统计学与 Python

- [ ] **第 8 天**：安装 Python 并运行你的第一个脚本：[code/README.md](../code/README.md)。
- [ ] **第 9 天**：[大数定律与中心极限定理](https://hft.md/learn/lln-clt/)。为什么一年运气好并不能说明什么。
- [ ] **第 10 天**：[置信区间](https://hft.md/learn/confidence-intervals/) + [t 统计量](https://hft.md/formulas/statistics/t-statistic/)。
- [ ] **第 11 天**：[回归](https://hft.md/learn/regression/)。用 Python 计算一只股票的 beta。
- [ ] **第 12 天**：数据日：[数据源](../tools/data-sources.md)。下载 SPY、TLT、GLD；计算收益率、波动率、相关性和回撤。
- [ ] **第 13 天**：[时间序列基础](../foundations/time-series.md)：自相关、均值回归、波动率聚集。
- [ ] **第 14 天**：复习并休息。浏览[术语表](../glossary.md)。

<a id="week-3--strategies"></a>
## 第 3 周 · 策略

- [ ] **第 15 天**：[策略类别](../strategies/README.md#families-at-a-glance)。每类交易的对手方是谁？
- [ ] **第 16 天**：[时间序列动量](../strategies/multi-asset/time-series-momentum.md)。运行 `python code/strategies/time_series_momentum.py`。
- [ ] **第 17 天**：[横截面动量](../strategies/equities/cross-sectional-momentum.md)。运行对应脚本。
- [ ] **第 18 天**：[价值](../strategies/equities/value-book-to-market.md) + [质量](../strategies/equities/quality-profitability.md)。
- [ ] **第 19 天**：[低波动率](../strategies/equities/low-volatility.md)。运行对应脚本；比较 Sharpe，而不是 CAGR。
- [ ] **第 20 天**：[外汇套息](../strategies/currencies/fx-carry.md) + [波动率风险溢价](../strategies/options-volatility/volatility-risk-premium.md)：也就是“卖保险”。
- [ ] **第 21 天**：[配对交易](../strategies/equities/pairs-trading.md)。选两个你想要的 ticker 跑一遍。

<a id="week-4--backtesting-risk-codex"></a>
## 第 4 周 · 回测、风险与 Codex

- [ ] **第 22 天**：[回测中的 12 个陷阱](../backtesting/pitfalls.md)。
- [ ] **第 23 天**：[重要指标](../backtesting/metrics.md)。用 `--synthetic` 运行任意策略。它在噪声数据上“有效”吗？
- [ ] **第 24 天**：[回测前检查清单](../backtesting/checklist.md)。用它检查一个脚本。
- [ ] **第 25 天**：[仓位规模](../risk/position-sizing.md) + [Kelly](../risk/kelly.md) + [hft.md 的 Kelly 课程](https://hft.md/learn/kelly/)。
- [ ] **第 26 天**：[回撤与崩盘](../risk/drawdowns-and-crashes.md) + [hft.md 崩盘指南](https://hft.md/crash/)。
- [ ] **第 27 天**：[Codex 配置](../chatgpt/getting-started.md)。在这个仓库中运行 `codex`，试试 `learn` skill（输入 `$learn`）。
- [ ] **第 28 天**：[工作流：想法 → 规格 → 回测](../chatgpt/workflows.md)。为你自己的想法写一份规格说明。
- [ ] **第 29 天**：用留出数据回测你的想法。请怀疑派来挑刺：[![Ask ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-10A37F?style=flat-square&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E6%89%AE%E6%BC%94%E4%B8%80%E4%BD%8D%E4%B8%A5%E8%8B%9B%E7%9A%84%E9%87%8F%E5%8C%96%E5%AE%A1%E6%9F%A5%E5%91%98%E3%80%82%E6%88%91%E4%BC%9A%E7%B2%98%E8%B4%B4%E5%9B%9E%E6%B5%8B%E4%BB%A3%E7%A0%81%E5%92%8C%E7%BB%93%E6%9E%9C%EF%BC%9B%E8%AF%B7%E8%AF%B4%E6%98%8E%E7%90%86%E7%94%B1%EF%BC%8C%E7%BB%99%E5%87%BA%E9%80%9A%E8%BF%87%2F%E4%BF%AE%E6%94%B9%2F%E6%8B%92%E7%BB%9D%E7%9A%84%E7%BB%93%E8%AE%BA%EF%BC%8C%E5%B9%B6%E6%8C%87%E5%87%BA%E4%B8%8B%E4%B8%80%E6%AD%A5%E8%A6%81%E8%BF%90%E8%A1%8C%E7%9A%843%E9%A1%B9%E6%B5%8B%E8%AF%95%E3%80%82)
- [ ] **第 30 天**：写下你的模拟交易规则：每日最大亏损、退出条件，以及哪些情况会证明你的判断错了。🎉

**完成了？** 把第 30 天的回测图表发到 𝕏，并标记 **[@waveking1314](https://x.com/waveking1314)**。我会分享不错的作品。

> [!TIP]
> **喜欢这些内容吗？** 我几乎每天都会在 𝕏 上发布新的免费量化 / AI 交易资源。  
> [![Follow @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 在 **[hft.md](https://hft.md)** 用 3D 学数学

---

<div align="center">

**[🗺️ 学习路线图](../learning-map/README.md)** · **[🏠 首页](../README.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 用 ChatGPT 做交易](../chatgpt/README.md)**

[![Follow @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>由 <a href="https://x.com/waveking1314">@waveking1314</a> 制作 · 在 <a href="https://hft.md">hft.md</a> 学数学 · 仅供教育用途，不构成财务建议</sub>


</div>
