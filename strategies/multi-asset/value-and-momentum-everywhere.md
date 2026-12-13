<sub>[策略](../README.md) › [🌍 多资产](README.md)</sub>

<a id="value--momentum-everywhere"></a>
# 价值 + 动量无处不在

> **在每个资产类别里结合便宜程度和趋势，两者互相对冲。**

[![Ask ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E9%98%85%E8%AF%BB%20https%3A%2F%2Fgithub.com%2FAllencake%2Fawesome-chatgpt-trading%2Fblob%2Fmain%2Fstrategies%2Fmulti-asset%2Fvalue-and-momentum-everywhere.md%EF%BC%8C%E5%83%8F%E6%95%99%E4%B8%80%E4%B8%AA%E8%81%AA%E6%98%8E%E7%9A%84%2015%20%E5%B2%81%E5%AD%A6%E7%94%9F%E9%82%A3%E6%A0%B7%E7%BB%99%E6%88%91%E8%AE%B2%E3%80%8C%E4%BB%B7%E5%80%BC%20%2B%20%E5%8A%A8%E9%87%8F%E6%97%A0%E5%A4%84%E4%B8%8D%E5%9C%A8%E3%80%8D%E8%BF%99%E4%B8%AA%E4%BA%A4%E6%98%93%E7%AD%96%E7%95%A5%E3%80%82%E7%94%A8%E4%B8%80%E4%B8%AA%E5%85%B7%E4%BD%93%E7%9A%84%E6%95%B0%E5%AD%97%E4%BE%8B%E5%AD%90%EF%BC%8C%E8%A7%A3%E9%87%8A%E5%AE%83%E4%B8%BA%E4%BB%80%E4%B9%88%E5%8F%AF%E8%83%BD%E6%9C%89%E6%95%88%E3%80%81%E5%8F%88%E4%BC%9A%E6%80%8E%E4%B9%88%E5%A4%B1%E6%95%88%EF%BC%8C%E7%84%B6%E5%90%8E%E4%B8%80%E6%AC%A1%E9%97%AE%E6%88%91%203%20%E4%B8%AA%E9%97%AE%E9%A2%98%E8%80%83%E6%88%91%EF%BC%8C%E6%AF%8F%E6%AC%A1%E9%83%BD%E7%AD%89%E6%88%91%E5%9B%9E%E7%AD%94%E3%80%82)

| 难度 | 持有周期 | 市场 | 可运行代码 |
|---|---|---|---|
| 🟡 进阶 | 每月 | 股票、国家、债券、外汇、商品 | 让 ChatGPT 帮你搭 ↓ |

<a id="-the-idea-in-plain-english"></a>
## 💡 一句话讲清楚

价值和动量在很多资产类别里都能赚到溢价，而且两者负相关：一个表现差的年份，另一个往往表现好。50/50 的组合比单独任何一个都平稳得多。

<a id="-why-might-it-work"></a>
## 🤔 为什么可能有效？

- 价值买入下跌后变便宜的东西，动量买入正在上涨的东西。两者天然相反，所以能互相分散。

<a id="-the-rules"></a>
## 📐 规则

1. 为每个资产类别定义价值（比如股票用账面/价格，商品和外汇用 5 年反转，债券用实际收益率）和动量（12-1 收益）。
2. 分别构建多空组合，然后在资产类别内部和之间按 50/50 组合，并调整到风险相等。

<a id="-data-you-need"></a>
## 🗂️ 你需要的数据

- 每个资产类别的价格和一个价值指标

<a id="-how-it-fails-read-this-twice"></a>
## ⚠️ 怎么翻车（请读两遍）

- 设计选择很多，隐藏的自由度也多；要事先定好。

<a id="-learn-it-with-chatgpt-one-click-each"></a>
## 🤖 用 ChatGPT 学：每个一键直达

| 你想要 | 点这里 |
|---|---|
| 简单讲解 + 考我 | [▶ Ask ChatGPT](https://chatgpt.com/?q=%E9%98%85%E8%AF%BB%20https%3A%2F%2Fgithub.com%2FAllencake%2Fawesome-chatgpt-trading%2Fblob%2Fmain%2Fstrategies%2Fmulti-asset%2Fvalue-and-momentum-everywhere.md%EF%BC%8C%E5%83%8F%E6%95%99%E4%B8%80%E4%B8%AA%E8%81%AA%E6%98%8E%E7%9A%84%2015%20%E5%B2%81%E5%AD%A6%E7%94%9F%E9%82%A3%E6%A0%B7%E7%BB%99%E6%88%91%E8%AE%B2%E3%80%8C%E4%BB%B7%E5%80%BC%20%2B%20%E5%8A%A8%E9%87%8F%E6%97%A0%E5%A4%84%E4%B8%8D%E5%9C%A8%E3%80%8D%E8%BF%99%E4%B8%AA%E4%BA%A4%E6%98%93%E7%AD%96%E7%95%A5%E3%80%82%E7%94%A8%E4%B8%80%E4%B8%AA%E5%85%B7%E4%BD%93%E7%9A%84%E6%95%B0%E5%AD%97%E4%BE%8B%E5%AD%90%EF%BC%8C%E8%A7%A3%E9%87%8A%E5%AE%83%E4%B8%BA%E4%BB%80%E4%B9%88%E5%8F%AF%E8%83%BD%E6%9C%89%E6%95%88%E3%80%81%E5%8F%88%E4%BC%9A%E6%80%8E%E4%B9%88%E5%A4%B1%E6%95%88%EF%BC%8C%E7%84%B6%E5%90%8E%E4%B8%80%E6%AC%A1%E9%97%AE%E6%88%91%203%20%E4%B8%AA%E9%97%AE%E9%A2%98%E8%80%83%E6%88%91%EF%BC%8C%E6%AF%8F%E6%AC%A1%E9%83%BD%E7%AD%89%E6%88%91%E5%9B%9E%E7%AD%94%E3%80%82) |
| 写出完整的 Python 回测 | [▶ Ask ChatGPT](https://chatgpt.com/?q=%E4%BB%A5%20https%3A%2F%2Fgithub.com%2FAllencake%2Fawesome-chatgpt-trading%2Fblob%2Fmain%2Fstrategies%2Fmulti-asset%2Fvalue-and-momentum-everywhere.md%20%E4%B8%BA%E8%A7%84%E6%A0%BC%EF%BC%8C%E7%94%A8%20pandas%20%E5%92%8C%20yfinance%20%E5%86%99%E4%B8%80%E4%B8%AA%E5%AE%8C%E6%95%B4%E3%80%81%E5%8F%AF%E8%BF%90%E8%A1%8C%E7%9A%84%E3%80%8C%E4%BB%B7%E5%80%BC%20%2B%20%E5%8A%A8%E9%87%8F%E6%97%A0%E5%A4%84%E4%B8%8D%E5%9C%A8%E3%80%8DPython%20%E5%9B%9E%E6%B5%8B%E3%80%82%E8%A7%84%E5%88%99%EF%BC%9A%E4%BF%A1%E5%8F%B7%E5%8F%AA%E7%94%A8%E8%BF%87%E5%8E%BB%E7%9A%84%E6%95%B0%E6%8D%AE%EF%BC%8C%E4%B8%8B%E4%B8%80%E6%A0%B9%20K%20%E7%BA%BF%E6%88%90%E4%BA%A4%EF%BC%8C%E8%AE%A1%E5%85%A5%2010%20bps%20%E6%88%90%E6%9C%AC%EF%BC%9B%E5%88%86%E5%88%AB%E6%8A%A5%E5%91%8A%E5%85%A8%E6%A0%B7%E6%9C%AC%E5%92%8C%E5%AE%8C%E5%85%A8%E6%B2%A1%E7%A2%B0%E8%BF%87%E7%9A%84%E6%9C%80%E5%90%8E%2030%25%20%E7%95%99%E5%87%BA%E6%A0%B7%E6%9C%AC%E7%9A%84%20CAGR%E3%80%81%E5%A4%8F%E6%99%AE%E6%AF%94%E7%8E%87%E3%80%81%E6%9C%80%E5%A4%A7%E5%9B%9E%E6%92%A4%E5%92%8C%E6%8D%A2%E6%89%8B%E7%8E%87%E3%80%82%E8%A7%A3%E9%87%8A%E6%AF%8F%E4%B8%80%E6%AE%B5%E4%BB%A3%E7%A0%81%E3%80%82) |
| 像怀疑派基金经理一样挑刺 | [▶ Ask ChatGPT](https://chatgpt.com/?q=%E4%BD%A0%E6%9D%A5%E5%BD%93%E4%B8%80%E4%B8%AA%E6%80%80%E7%96%91%E6%B4%BE%E7%9A%84%E9%87%8F%E5%8C%96%E5%AE%A1%E7%A8%BF%E4%BA%BA%E3%80%82%E9%92%88%E5%AF%B9%20https%3A%2F%2Fgithub.com%2FAllencake%2Fawesome-chatgpt-trading%2Fblob%2Fmain%2Fstrategies%2Fmulti-asset%2Fvalue-and-momentum-everywhere.md%20%E6%8F%8F%E8%BF%B0%E7%9A%84%E3%80%8C%E4%BB%B7%E5%80%BC%20%2B%20%E5%8A%A8%E9%87%8F%E6%97%A0%E5%A4%84%E4%B8%8D%E5%9C%A8%E3%80%8D%E7%AD%96%E7%95%A5%EF%BC%8C%E5%88%97%E5%87%BA%E5%AE%83%E7%9A%84%E5%9B%9E%E6%B5%8B%E7%9C%8B%E8%B5%B7%E6%9D%A5%E6%AF%94%E7%9C%9F%E5%AE%9E%E6%83%85%E5%86%B5%E6%9B%B4%E5%A5%BD%E7%9A%84%207%20%E4%B8%AA%E6%9C%80%E5%8F%AF%E8%83%BD%E5%8E%9F%E5%9B%A0%EF%BC%88%E6%9C%AA%E6%9D%A5%E5%87%BD%E6%95%B0%E3%80%81%E5%B9%B8%E5%AD%98%E8%80%85%E5%81%8F%E5%B7%AE%E3%80%81%E6%88%90%E6%9C%AC%E3%80%81%E5%AE%B9%E9%87%8F%E3%80%81%E6%95%B0%E6%8D%AE%E6%8C%96%E6%8E%98%E3%80%81%E5%B8%82%E5%9C%BA%E7%8A%B6%E6%80%81%E5%8F%98%E5%8C%96%E3%80%81%E6%8B%A5%E6%8C%A4%EF%BC%89%EF%BC%8C%E5%B9%B6%E7%BB%99%E6%AF%8F%E4%B8%80%E4%B8%AA%E5%8E%9F%E5%9B%A0%E4%B8%80%E4%B8%AA%E5%85%B7%E4%BD%93%E7%9A%84%E6%A3%80%E9%AA%8C%E6%96%B9%E6%B3%95%E3%80%82) |
| 值得测试的研究变体 | [▶ Ask ChatGPT](https://chatgpt.com/?q=%E7%BB%99%E6%88%91%205%20%E4%B8%AA%E5%80%BC%E5%BE%97%E6%B5%8B%E8%AF%95%E7%9A%84%E3%80%8C%E4%BB%B7%E5%80%BC%20%2B%20%E5%8A%A8%E9%87%8F%E6%97%A0%E5%A4%84%E4%B8%8D%E5%9C%A8%E3%80%8D%E7%AD%96%E7%95%A5%EF%BC%88https%3A%2F%2Fgithub.com%2FAllencake%2Fawesome-chatgpt-trading%2Fblob%2Fmain%2Fstrategies%2Fmulti-asset%2Fvalue-and-momentum-everywhere.md%29%EF%BC%89%E7%A0%94%E7%A9%B6%E5%8F%98%E4%BD%93%EF%BC%8C%E6%8C%89%E5%AE%83%E4%BB%AC%E6%9B%B4%E5%8F%AF%E8%83%BD%E7%A8%B3%E5%81%A5%E8%80%8C%E4%B8%8D%E6%98%AF%E8%BF%87%E6%8B%9F%E5%90%88%E7%9A%84%E7%A8%8B%E5%BA%A6%E6%8E%92%E5%BA%8F%EF%BC%8C%E5%B9%B6%E8%AF%B4%E6%98%8E%E4%BB%80%E4%B9%88%E6%A0%B7%E7%9A%84%E7%BB%93%E6%9E%9C%E4%BC%9A%E8%AE%A9%E6%88%91%E6%94%BE%E5%BC%83%E6%AF%8F%E4%B8%80%E4%B8%AA%E3%80%82) |

<a id="-learn-the-maths-behind-it-free-interactive-3d-on-hftmd"></a>
## 📘 学背后的数学（免费，hft.md 上的交互式 3D）

- [第 05 课 · 相关性](https://hft.md/learn/correlation/)
- [分散投资](https://hft.md/formulas/risk/diversification/)
- [组合方差](https://hft.md/formulas/risk/portfolio-variance/)
- [全部 94 个量化公式](https://hft.md/formulas/) · [完整的 21 课课程](https://hft.md/learn/)

<a id="-mcp-servers-for-this-they-work-in-codex-too"></a>
## 🧰 相关的 MCP 服务器（在 Codex 里也能用）

- 更多交易类 MCP 服务器见 **[quants.md](https://quants.md/mcps/)**

<a id="-original-research"></a>
## 📄 原始研究

Asness, C. S., Moskowitz, T. J. & Pedersen, L. H. (2013). *Value and Momentum Everywhere.* Journal of Finance, 68(3).

<sub>用标题在 Google Scholar 或 SSRN 上搜索免费版本。让 ChatGPT 按[从论文到规则的工作流](../../chatgpt/workflows.md#2-paper--rules)总结它。</sub>

<a id="-related-strategies"></a>
## 🔗 相关策略

[时间序列动量（趋势跟踪）](time-series-momentum.md) · [趋势过滤资产配置（10 月均线）](trend-filter-asset-allocation.md) · [双动量](dual-momentum.md) · [风险平价](risk-parity.md) · [波动率管理组合](volatility-targeting.md) · [万圣节效应（「五月卖出」）](halloween-sell-in-may.md)

> [!TIP]
> **觉得有用？** 我几乎每天都会在 𝕏 上发布新的免费量化 / AI 交易资源。  
> [![Follow @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 3D 数学课在 **[hft.md](https://hft.md)**

> [!CAUTION]
> 教育内容，不构成投资建议。论文和回测里的历史表现不代表未来结果。先做模拟交易。

---

<div align="center">

**[🗺️ 学习地图](../../learning-map/README.md)** · **[🏠 首页](../../README.md)** · **[📈 策略](../../strategies/README.md)** · **[🤖 用 ChatGPT 做交易](../../chatgpt/README.md)**

[![Follow @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>整理维护 <a href="https://x.com/waveking1314">@waveking1314</a> · 数学课在 <a href="https://hft.md">hft.md</a> · 仅供学习，不构成投资建议</sub>

</div>
