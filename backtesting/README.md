<a id="-backtesting-without-lying-to-yourself"></a>
# 🧯 回测，别自欺欺人

回测是对“当时可能发生什么”的模拟。它是量化交易中最有用、也最危险的工具：有用是因为它快速又便宜，危险是因为很容易做出看起来惊艳、实际毫无意义的回测。

| 页面 | 你将学到什么 |
|---|---|
| [⚠️ 12 个常见陷阱](pitfalls.md) | 回测常见的各种失真方式，以及每种问题的修正方法 |
| [📏 关键指标](metrics.md) | Sharpe、回撤、换手率、t 统计量，以及哪些指标可以忽略 |
| [✅ 开测前检查清单](checklist.md) | 在相信结果之前要做的 25 项检查 |

<a id="the-three-golden-rules"></a>
## 三条黄金规则

1. **只使用当时能够获取的信息。** *t* 日的信号在 *t+1* 日交易。基本面数据从其发布日期起使用。指数成分股按当时的情况取值。
2. **计入真实的交易成本。** 佣金、价差、滑点、借券费、资金费率。如果成本估计翻倍后优势就消失，那就说明你并没有优势。
3. **只在从未碰过的数据上测试一次。** 留出一份样本外数据；只有策略定稿后才查看它。

[`code/`](../code/README.md) 中的全部 13 个脚本默认遵循这些规则：下一根 bar 执行、每笔交易都计入成本，并分别打印全样本和未经使用的最后 30% 留出样本的统计数据。

<a id="chatgpt-as-your-skeptic"></a>
## 让 ChatGPT 扮演质疑者

[![向 ChatGPT 提问](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E8%AF%B7%E4%BD%A0%E6%89%AE%E6%BC%94%E9%87%8F%E5%8C%96%E5%9F%BA%E9%87%91%E7%9A%84%E9%A3%8E%E9%99%A9%E8%B4%9F%E8%B4%A3%E4%BA%BA%EF%BC%8C%E5%AE%A1%E6%9F%A5%E4%B8%80%E4%BD%8D%E5%88%9D%E7%BA%A7%E7%A0%94%E7%A9%B6%E5%91%98%E7%9A%84%E5%9B%9E%E6%B5%8B%E3%80%82%E6%88%91%E4%BC%9A%E7%B2%98%E8%B4%B4%E4%BB%A3%E7%A0%81%E5%92%8C%E7%BB%93%E6%9E%9C%E3%80%82%E8%AF%B7%E6%A3%80%E6%9F%A5%EF%BC%9A%E6%9C%AA%E6%9D%A5%E5%87%BD%E6%95%B0%E5%81%8F%E8%AF%AF%E3%80%81%E7%94%9F%E5%AD%98%E8%80%85%E5%81%8F%E5%B7%AE%E3%80%81%E4%B8%8D%E7%8E%B0%E5%AE%9E%E7%9A%84%E6%88%90%E4%BA%A4%E3%80%81%E7%BC%BA%E5%A4%B1%E6%88%96%E8%BF%87%E4%BD%8E%E7%9A%84%E6%88%90%E6%9C%AC%E3%80%81%E6%95%B0%E6%8D%AE%E6%8E%A2%E6%9F%A5%EF%BC%88%E5%B0%9D%E8%AF%95%E4%BA%86%E5%A4%9A%E5%B0%91%E7%A7%8D%E5%8F%98%E4%BD%93%EF%BC%9F%EF%BC%89%E3%80%81%E6%A0%B7%E6%9C%AC%E8%BF%87%E7%9F%AD%E3%80%81%E5%B8%82%E5%9C%BA%E7%8A%B6%E6%80%81%E4%BE%9D%E8%B5%96%E5%92%8C%E7%AD%96%E7%95%A5%E5%AE%B9%E9%87%8F%E3%80%82%E8%AF%B7%E7%BB%99%E5%87%BA%E7%BB%93%E8%AE%BA%EF%BC%88%E9%80%9A%E8%BF%87%20%2F%20%E4%BF%AE%E6%94%B9%20%2F%20%E6%8B%92%E7%BB%9D%EF%BC%89%EF%BC%8C%E5%B9%B6%E6%8C%87%E5%87%BA%E6%8E%A5%E4%B8%8B%E6%9D%A5%E6%9C%80%E9%87%8D%E8%A6%81%E7%9A%843%E9%A1%B9%E6%B5%8B%E8%AF%95%E3%80%82%E7%AD%89%E6%88%91%E7%B2%98%E8%B4%B4%E3%80%82)

想自动化完成这些工作？在 Codex 中打开此仓库，并使用 [ChatGPT 量化交易指南](../chatgpt/README.md)中列出的技能来回测和评估策略。参阅[研究工作流](../chatgpt/workflows.md)，了解各步骤如何衔接。

<a id="learn-the-statistics-behind-it"></a>
## 学习背后的统计学

- [交易者统计学](../foundations/statistics.md)：t 统计量、置信区间、多重检验
- hft.md：[第 07 课 · 置信区间](https://hft.md/learn/confidence-intervals/) · [第 09 课 · 偏差—方差](https://hft.md/learn/bias-variance/) · [Sharpe 比率](https://hft.md/formulas/risk/sharpe-ratio/) · [最大回撤](https://hft.md/formulas/risk/max-drawdown/)

> [!TIP]
> **喜欢这些内容吗？** 我几乎每天都会在 𝕏 上分享一个免费的量化 / AI 交易资源。  
> [![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 在 **[hft.md](https://hft.md)** 学习 3D 数学

---

<div align="center">

**[🗺️ 学习路线图](../learning-map/README.md)** · **[🏠 首页](../README.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 ChatGPT 量化交易指南](../chatgpt/README.md)**

[![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>由 <a href="https://x.com/waveking1314">@waveking1314</a> 制作 · 在 <a href="https://hft.md">hft.md</a> 学习数学 · 仅供教育用途，不构成投资建议</sub>

</div>
