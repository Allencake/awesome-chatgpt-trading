<sub>[策略](../README.md) › [🎢 期权与波动率](README.md)</sub>

<a id="volatility-risk-premium-put-writing"></a>
# 波动率风险溢价（卖出看跌期权）

> **期权通常按比实际更大的波动来定价，卖方赚取这个差距。**

[![Ask ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E9%98%85%E8%AF%BB%20https%3A%2F%2Fgithub.com%2FAllencake%2Fawesome-chatgpt-trading%2Fblob%2Fmain%2Fstrategies%2Foptions-volatility%2Fvolatility-risk-premium.md%EF%BC%8C%E5%83%8F%E6%95%99%E4%B8%80%E4%B8%AA%E8%81%AA%E6%98%8E%E7%9A%84%2015%20%E5%B2%81%E5%AD%A6%E7%94%9F%E9%82%A3%E6%A0%B7%E7%BB%99%E6%88%91%E8%AE%B2%E3%80%8C%E6%B3%A2%E5%8A%A8%E7%8E%87%E9%A3%8E%E9%99%A9%E6%BA%A2%E4%BB%B7%EF%BC%88%E5%8D%96%E5%87%BA%E7%9C%8B%E8%B7%8C%E6%9C%9F%E6%9D%83%EF%BC%89%E3%80%8D%E8%BF%99%E4%B8%AA%E4%BA%A4%E6%98%93%E7%AD%96%E7%95%A5%E3%80%82%E7%94%A8%E4%B8%80%E4%B8%AA%E5%85%B7%E4%BD%93%E7%9A%84%E6%95%B0%E5%AD%97%E4%BE%8B%E5%AD%90%EF%BC%8C%E8%A7%A3%E9%87%8A%E5%AE%83%E4%B8%BA%E4%BB%80%E4%B9%88%E5%8F%AF%E8%83%BD%E6%9C%89%E6%95%88%E3%80%81%E5%8F%88%E4%BC%9A%E6%80%8E%E4%B9%88%E5%A4%B1%E6%95%88%EF%BC%8C%E7%84%B6%E5%90%8E%E4%B8%80%E6%AC%A1%E9%97%AE%E6%88%91%203%20%E4%B8%AA%E9%97%AE%E9%A2%98%E8%80%83%E6%88%91%EF%BC%8C%E6%AF%8F%E6%AC%A1%E9%83%BD%E7%AD%89%E6%88%91%E5%9B%9E%E7%AD%94%E3%80%82)

| 难度 | 持有周期 | 市场 | 可运行代码 |
|---|---|---|---|
| 🟡 进阶 | 每月 | 指数期权 | 让 ChatGPT 帮你搭 ↓ |

<a id="-the-idea-in-plain-english"></a>
## 💡 一句话讲清楚

隐含波动率（期权价格所预测的波动）通常高于之后实际发生的波动。卖出期权，比如有现金担保的指数看跌期权，能随时间赚到这个差额。这就像开一家保险公司。

<a id="-why-might-it-work"></a>
## 🤔 为什么可能有效？

- 投资者愿意为崩盘保护多付钱，就像买保险的人一样。

<a id="-the-rules"></a>
## 📐 规则

1. 每月卖出一个月期的平值（或略虚值）指数看跌期权。
2. 持有等于行权价的现金，让仓位完全有抵押（没有隐性杠杆）。
3. 持有到期或在到期前展期；仓位要小。

<a id="-data-you-need"></a>
## 🗂️ 你需要的数据

- 期权价格和隐含波动率（CBOE 数据、券商 API）

<a id="-how-it-fails-read-this-twice"></a>
## ⚠️ 怎么翻车（请读两遍）

- 平时小赚，偶尔巨亏（2018 年 2 月、2020 年 3 月）。
- 加杠杆裸卖期权是账户爆仓的常见原因。先看破产风险。

<a id="-learn-it-with-chatgpt-one-click-each"></a>
## 🤖 用 ChatGPT 学：每个一键直达

| 你想要 | 点这里 |
|---|---|
| 简单讲解 + 考我 | [▶ Ask ChatGPT](https://chatgpt.com/?q=%E9%98%85%E8%AF%BB%20https%3A%2F%2Fgithub.com%2FAllencake%2Fawesome-chatgpt-trading%2Fblob%2Fmain%2Fstrategies%2Foptions-volatility%2Fvolatility-risk-premium.md%EF%BC%8C%E5%83%8F%E6%95%99%E4%B8%80%E4%B8%AA%E8%81%AA%E6%98%8E%E7%9A%84%2015%20%E5%B2%81%E5%AD%A6%E7%94%9F%E9%82%A3%E6%A0%B7%E7%BB%99%E6%88%91%E8%AE%B2%E3%80%8C%E6%B3%A2%E5%8A%A8%E7%8E%87%E9%A3%8E%E9%99%A9%E6%BA%A2%E4%BB%B7%EF%BC%88%E5%8D%96%E5%87%BA%E7%9C%8B%E8%B7%8C%E6%9C%9F%E6%9D%83%EF%BC%89%E3%80%8D%E8%BF%99%E4%B8%AA%E4%BA%A4%E6%98%93%E7%AD%96%E7%95%A5%E3%80%82%E7%94%A8%E4%B8%80%E4%B8%AA%E5%85%B7%E4%BD%93%E7%9A%84%E6%95%B0%E5%AD%97%E4%BE%8B%E5%AD%90%EF%BC%8C%E8%A7%A3%E9%87%8A%E5%AE%83%E4%B8%BA%E4%BB%80%E4%B9%88%E5%8F%AF%E8%83%BD%E6%9C%89%E6%95%88%E3%80%81%E5%8F%88%E4%BC%9A%E6%80%8E%E4%B9%88%E5%A4%B1%E6%95%88%EF%BC%8C%E7%84%B6%E5%90%8E%E4%B8%80%E6%AC%A1%E9%97%AE%E6%88%91%203%20%E4%B8%AA%E9%97%AE%E9%A2%98%E8%80%83%E6%88%91%EF%BC%8C%E6%AF%8F%E6%AC%A1%E9%83%BD%E7%AD%89%E6%88%91%E5%9B%9E%E7%AD%94%E3%80%82) |
| 写出完整的 Python 回测 | [▶ Ask ChatGPT](https://chatgpt.com/?q=%E4%BB%A5%20https%3A%2F%2Fgithub.com%2FAllencake%2Fawesome-chatgpt-trading%2Fblob%2Fmain%2Fstrategies%2Foptions-volatility%2Fvolatility-risk-premium.md%20%E4%B8%BA%E8%A7%84%E6%A0%BC%EF%BC%8C%E7%94%A8%20pandas%20%E5%92%8C%20yfinance%20%E5%86%99%E4%B8%80%E4%B8%AA%E5%AE%8C%E6%95%B4%E3%80%81%E5%8F%AF%E8%BF%90%E8%A1%8C%E7%9A%84%E3%80%8C%E6%B3%A2%E5%8A%A8%E7%8E%87%E9%A3%8E%E9%99%A9%E6%BA%A2%E4%BB%B7%EF%BC%88%E5%8D%96%E5%87%BA%E7%9C%8B%E8%B7%8C%E6%9C%9F%E6%9D%83%EF%BC%89%E3%80%8DPython%20%E5%9B%9E%E6%B5%8B%E3%80%82%E8%A7%84%E5%88%99%EF%BC%9A%E4%BF%A1%E5%8F%B7%E5%8F%AA%E7%94%A8%E8%BF%87%E5%8E%BB%E7%9A%84%E6%95%B0%E6%8D%AE%EF%BC%8C%E4%B8%8B%E4%B8%80%E6%A0%B9%20K%20%E7%BA%BF%E6%88%90%E4%BA%A4%EF%BC%8C%E8%AE%A1%E5%85%A5%2010%20bps%20%E6%88%90%E6%9C%AC%EF%BC%9B%E5%88%86%E5%88%AB%E6%8A%A5%E5%91%8A%E5%85%A8%E6%A0%B7%E6%9C%AC%E5%92%8C%E5%AE%8C%E5%85%A8%E6%B2%A1%E7%A2%B0%E8%BF%87%E7%9A%84%E6%9C%80%E5%90%8E%2030%25%20%E7%95%99%E5%87%BA%E6%A0%B7%E6%9C%AC%E7%9A%84%20CAGR%E3%80%81%E5%A4%8F%E6%99%AE%E6%AF%94%E7%8E%87%E3%80%81%E6%9C%80%E5%A4%A7%E5%9B%9E%E6%92%A4%E5%92%8C%E6%8D%A2%E6%89%8B%E7%8E%87%E3%80%82%E8%A7%A3%E9%87%8A%E6%AF%8F%E4%B8%80%E6%AE%B5%E4%BB%A3%E7%A0%81%E3%80%82) |
| 像怀疑派基金经理一样挑刺 | [▶ Ask ChatGPT](https://chatgpt.com/?q=%E4%BD%A0%E6%9D%A5%E5%BD%93%E4%B8%80%E4%B8%AA%E6%80%80%E7%96%91%E6%B4%BE%E7%9A%84%E9%87%8F%E5%8C%96%E5%AE%A1%E7%A8%BF%E4%BA%BA%E3%80%82%E9%92%88%E5%AF%B9%20https%3A%2F%2Fgithub.com%2FAllencake%2Fawesome-chatgpt-trading%2Fblob%2Fmain%2Fstrategies%2Foptions-volatility%2Fvolatility-risk-premium.md%20%E6%8F%8F%E8%BF%B0%E7%9A%84%E3%80%8C%E6%B3%A2%E5%8A%A8%E7%8E%87%E9%A3%8E%E9%99%A9%E6%BA%A2%E4%BB%B7%EF%BC%88%E5%8D%96%E5%87%BA%E7%9C%8B%E8%B7%8C%E6%9C%9F%E6%9D%83%EF%BC%89%E3%80%8D%E7%AD%96%E7%95%A5%EF%BC%8C%E5%88%97%E5%87%BA%E5%AE%83%E7%9A%84%E5%9B%9E%E6%B5%8B%E7%9C%8B%E8%B5%B7%E6%9D%A5%E6%AF%94%E7%9C%9F%E5%AE%9E%E6%83%85%E5%86%B5%E6%9B%B4%E5%A5%BD%E7%9A%84%207%20%E4%B8%AA%E6%9C%80%E5%8F%AF%E8%83%BD%E5%8E%9F%E5%9B%A0%EF%BC%88%E6%9C%AA%E6%9D%A5%E5%87%BD%E6%95%B0%E3%80%81%E5%B9%B8%E5%AD%98%E8%80%85%E5%81%8F%E5%B7%AE%E3%80%81%E6%88%90%E6%9C%AC%E3%80%81%E5%AE%B9%E9%87%8F%E3%80%81%E6%95%B0%E6%8D%AE%E6%8C%96%E6%8E%98%E3%80%81%E5%B8%82%E5%9C%BA%E7%8A%B6%E6%80%81%E5%8F%98%E5%8C%96%E3%80%81%E6%8B%A5%E6%8C%A4%EF%BC%89%EF%BC%8C%E5%B9%B6%E7%BB%99%E6%AF%8F%E4%B8%80%E4%B8%AA%E5%8E%9F%E5%9B%A0%E4%B8%80%E4%B8%AA%E5%85%B7%E4%BD%93%E7%9A%84%E6%A3%80%E9%AA%8C%E6%96%B9%E6%B3%95%E3%80%82) |
| 值得测试的研究变体 | [▶ Ask ChatGPT](https://chatgpt.com/?q=%E7%BB%99%E6%88%91%205%20%E4%B8%AA%E5%80%BC%E5%BE%97%E6%B5%8B%E8%AF%95%E7%9A%84%E3%80%8C%E6%B3%A2%E5%8A%A8%E7%8E%87%E9%A3%8E%E9%99%A9%E6%BA%A2%E4%BB%B7%EF%BC%88%E5%8D%96%E5%87%BA%E7%9C%8B%E8%B7%8C%E6%9C%9F%E6%9D%83%EF%BC%89%E3%80%8D%E7%AD%96%E7%95%A5%EF%BC%88https%3A%2F%2Fgithub.com%2FAllencake%2Fawesome-chatgpt-trading%2Fblob%2Fmain%2Fstrategies%2Foptions-volatility%2Fvolatility-risk-premium.md%29%EF%BC%89%E7%A0%94%E7%A9%B6%E5%8F%98%E4%BD%93%EF%BC%8C%E6%8C%89%E5%AE%83%E4%BB%AC%E6%9B%B4%E5%8F%AF%E8%83%BD%E7%A8%B3%E5%81%A5%E8%80%8C%E4%B8%8D%E6%98%AF%E8%BF%87%E6%8B%9F%E5%90%88%E7%9A%84%E7%A8%8B%E5%BA%A6%E6%8E%92%E5%BA%8F%EF%BC%8C%E5%B9%B6%E8%AF%B4%E6%98%8E%E4%BB%80%E4%B9%88%E6%A0%B7%E7%9A%84%E7%BB%93%E6%9E%9C%E4%BC%9A%E8%AE%A9%E6%88%91%E6%94%BE%E5%BC%83%E6%AF%8F%E4%B8%80%E4%B8%AA%E3%80%82) |

<a id="-learn-the-maths-behind-it-free-interactive-3d-on-hftmd"></a>
## 📘 学背后的数学（免费，hft.md 上的交互式 3D）

- [隐含波动率](https://hft.md/formulas/options/implied-volatility/)
- [Black–Scholes 看涨期权](https://hft.md/formulas/options/black-scholes-call/)
- [Vega](https://hft.md/formulas/options/vega/)
- [Theta](https://hft.md/formulas/options/theta/)
- [破产风险](https://hft.md/formulas/risk/risk-of-ruin/)
- [全部 94 个量化公式](https://hft.md/formulas/) · [完整的 21 课课程](https://hft.md/learn/)

<a id="-mcp-servers-for-this-they-work-in-codex-too"></a>
## 🧰 相关的 MCP 服务器（在 Codex 里也能用）

- 更多交易类 MCP 服务器见 **[quants.md](https://quants.md/mcps/)**

<a id="-original-research"></a>
## 📄 原始研究

Carr, P. & Wu, L. (2009). *Variance Risk Premiums.* Review of Financial Studies, 22(3).

<sub>用标题在 Google Scholar 或 SSRN 上搜索免费版本。让 ChatGPT 按[从论文到规则的工作流](../../chatgpt/workflows.md#2-paper--rules)总结它。</sub>

<a id="-related-strategies"></a>
## 🔗 相关策略

[VIX 期货基差](vix-futures-basis.md) · [离散度交易](dispersion-trading.md)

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
