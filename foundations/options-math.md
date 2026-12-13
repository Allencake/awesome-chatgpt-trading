<sub>[基础](README.md)</sub>

<a id="-options-maths-for-traders"></a>
# 🎢 交易者的期权数学

期权让你不只交易方向，还能交易波动率。你需要的是少数几个概念，而不是整套随机微积分。

---

<a id="payoffs"></a>
## 收益结构

- **看涨期权：** 以行权价 K 买入的权利，到期收益 max(S − K, 0)
- **看跌期权：** 以 K 卖出的权利，到期收益 max(K − S, 0)
- 买方亏损有限（最多亏掉权利金）；卖方收益有限，亏损可能很大。

📘 [收益图（3D）](https://hft.md/formulas/options/payoff/)

<a id="putcall-parity"></a>
## 看跌看涨平价

C − P = S − K·e^(−rT)（欧式期权，不分红）。如果这个关系被打破，就存在套利机会。它也意味着：看涨期权 = 看跌期权 + 股票 − 债券。

📘 [看跌看涨平价](https://hft.md/formulas/options/put-call-parity/) · [远期价格](https://hft.md/formulas/options/forward-price/)

<a id="blackscholes-in-one-paragraph"></a>
## 一段话讲清 Black–Scholes

假设股票服从波动率 σ 恒定的几何布朗运动。那么期权可以通过持续交易股票被完全对冲，所以它的价格不依赖预期收益，只取决于 S、K、T、r 和 σ。唯一无法直接观察的输入是 **σ**。

📘 [几何布朗运动](https://hft.md/formulas/options/geometric-brownian-motion/) · [Black–Scholes 看涨期权](https://hft.md/formulas/options/black-scholes-call/) · [看跌期权](https://hft.md/formulas/options/black-scholes-put/) · [二叉树](https://hft.md/formulas/options/binomial-tree/)

<a id="implied-volatility"></a>
## 隐含波动率

把市场价格代入 Black–Scholes，反解出 σ，这就是隐含波动率（IV）：市场对未来波动率的预测，再加上一部分风险溢价。比较 IV 和已实现波动率，是[波动率风险溢价](../strategies/options-volatility/volatility-risk-premium.md)的基础。

📘 [隐含波动率](https://hft.md/formulas/options/implied-volatility/)

<a id="the-greeks"></a>
## 希腊字母

| 希腊字母 | 对什么敏感 | 交易者眼里的含义 |
|---|---|---|
| [Delta](https://hft.md/formulas/options/delta/) | 标的价格 | 相当于持有多少股；对冲比率 |
| [Gamma](https://hft.md/formulas/options/gamma/) | Delta 的变化 | 你的对冲多快会失效；做多 Gamma 喜欢大行情 |
| [Vega](https://hft.md/formulas/options/vega/) | 隐含波动率 | 你对波动率的押注 |
| [Theta](https://hft.md/formulas/options/theta/) | 时间流逝 | 期权买方每天付给卖方的「租金」 |
| [Rho](https://hft.md/formulas/options/rho/) | 利率 | 对短期期权通常影响不大 |

**Gamma 与 Theta** 是核心权衡：买入期权 = 做多 Gamma，支付 Theta；卖出期权 = 收取 Theta，做空 Gamma。[Gamma 剥头皮](https://hft.md/formulas/options/gamma-scalping/)展示了 Delta 对冲如何把已实现波动率变成盈亏。


[![Ask ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E7%94%A8%E4%B8%80%E4%B8%AA%E8%B4%AF%E7%A9%BF%E5%A7%8B%E7%BB%88%E7%9A%84%E4%BE%8B%E5%AD%90%E7%BB%99%E6%88%91%E8%AE%B2%E6%9C%9F%E6%9D%83%E5%B8%8C%E8%85%8A%E5%AD%97%E6%AF%8D%EF%BC%9A%E4%B8%80%E5%8F%AA%2030%20%E5%A4%A9%E3%80%81%E5%B9%B3%E5%80%BC%E3%80%81%E6%A0%87%E7%9A%84%E8%82%A1%E7%A5%A8%20100%20%E7%BE%8E%E5%85%83%E3%80%81%E9%9A%90%E5%90%AB%E6%B3%A2%E5%8A%A8%E7%8E%87%2020%25%20%E7%9A%84%E7%9C%8B%E6%B6%A8%E6%9C%9F%E6%9D%83%E3%80%82%E7%BB%99%E5%87%BA%20delta%E3%80%81gamma%E3%80%81vega%20%E5%92%8C%20theta%20%E7%9A%84%E8%BF%91%E4%BC%BC%E5%80%BC%EF%BC%8C%E8%AF%B4%E6%98%8E%E5%A6%82%E6%9E%9C%E8%82%A1%E7%A5%A8%E6%98%8E%E5%A4%A9%E6%B6%A8%E8%B7%8C%205%25%EF%BC%8C%E6%88%96%E8%80%85%E4%B8%80%E5%91%A8%E6%A8%AA%E7%9B%98%E4%B8%8D%E5%8A%A8%EF%BC%8C%E6%88%91%E7%9A%84%E7%9B%88%E4%BA%8F%E4%BC%9A%E6%80%8E%E6%A0%B7%EF%BC%8C%E4%BB%A5%E5%8F%8A%E4%B8%BA%E4%BB%80%E4%B9%88%E6%9C%9F%E6%9D%83%E5%8D%96%E6%96%B9%E6%98%AF%E3%80%8C%E5%81%9A%E7%A9%BA%20Gamma%E3%80%8D%E3%80%82%E7%84%B6%E5%90%8E%E8%80%83%E8%80%83%E6%88%91%E3%80%82)

<a id="mcp-servers-for-options-they-work-in-codex-too"></a>
## 期权相关的 MCP 服务器（在 Codex 里也能用）

- [Alpha Vantage MCP](https://quants.md/mcps/alpha-vantage-mcp/)：用免费 key 获取带希腊字母的期权数据

---

回到 [🧮 基础](README.md) · 前往 [📈 策略](../strategies/README.md)

> [!TIP]
> **觉得有用？** 我几乎每天都会在 𝕏 上发布新的免费量化 / AI 交易资源。  
> [![Follow @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 3D 数学课在 **[hft.md](https://hft.md)**

---

<div align="center">

**[🗺️ 学习地图](../learning-map/README.md)** · **[🏠 首页](../README.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 用 ChatGPT 做交易](../chatgpt/README.md)**

[![Follow @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>整理维护 <a href="https://x.com/waveking1314">@waveking1314</a> · 数学课在 <a href="https://hft.md">hft.md</a> · 仅供学习，不构成投资建议</sub>

</div>
