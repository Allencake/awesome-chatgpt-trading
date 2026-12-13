<sub>[链上量化](README.md)</sub>

<a id="-prediction-markets"></a>
# 🎲 预测市场

如果某个事件发生时合约支付 $1，那么它的交易价格会在 $0 到 $1 之间。价格反映了市场群体隐含的概率。Polymarket（基于加密货币）和 Kalshi（受美国监管）是最大的交易平台。

<a id="the-only-question-that-matters"></a>
## 唯一重要的问题

> 我的概率估计是否**比市场校准得更好**，而且优势是否超过手续费和价差？

当你相信事件发生概率为 p，以价格 q 买入一份 $1 合约时，其期望值为：**EV = p − q**（未计手续费）。

<a id="a-disciplined-process"></a>
## 严谨的流程

1. **先写下你的概率估计**，再看市场价格（避免锚定效应）。
2. 从**基础比率**入手（这类事件通常多久发生一次？），再根据证据更新判断。这就是[贝叶斯方法](../foundations/probability.md#bayes-theorem)。
3. 只有当 |p − q| 超过成本并留有安全边际时才交易。
4. 用**凯利分数的分数比例**确定仓位：对于二元合约，买入“是”时 f* = (p − q) / (1 − q)。实际仓位取其四分之一到一半。参见[凯利准则](../risk/kelly.md)。
5. **跟踪校准情况**：你判断概率为 70% 的事件中，实际是否约有 70% 发生？不跟踪就无法知道自己是否有预测能力。
6. 阅读**结算规则**；许多亏损源于误解了事件判定标准。

<a id="known-patterns"></a>
## 已知规律

- **热门选项—冷门选项偏差：** 在博彩类市场中，冷门选项往往定价过高。
- **薄弱市场更新缓慢：** 新闻出现后，交易清淡的市场反应往往滞后。
- **同一事件的跨平台价差：** 如果结算规则完全一致，就可能构成纯套利机会。

📘 [第 01 课 · 贝叶斯](https://hft.md/learn/bayes/) · [第 02 课 · 期望值](https://hft.md/learn/expectation/) · [第 20 课 · 凯利](https://hft.md/learn/kelly/)

<a id="mcp-servers-for-this-they-work-in-codex-too"></a>
## 可用于此领域的 MCP 服务器（Codex 也能用）

[Polymarket 工具](https://quants.md/brokers/polymarket/) · [Kalshi 工具](https://quants.md/brokers/kalshi/) · [prediction-market-mcp](https://quants.md/mcps/prediction-market-mcp/)（汇总多个平台的赔率） · [DepthFeed MCP](https://quants.md/mcps/depthfeed-mcp/)（订单簿深度）

策略页面：[预测市场定价偏差](../strategies/market-microstructure/prediction-market-mispricing.md)

[![向 ChatGPT 提问](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E8%AF%B7%E5%BD%93%E6%88%91%E7%9A%84%E9%A2%84%E6%B5%8B%E5%B8%82%E5%9C%BA%E9%A2%84%E6%B5%8B%E6%95%99%E7%BB%83%E3%80%82%E4%B8%BA%E6%88%91%E6%8F%90%E4%BE%9B%E4%B8%80%E4%BB%BD%E9%A2%84%E6%B5%8B%E5%B7%A5%E4%BD%9C%E8%A1%A8%EF%BC%8C%E5%8C%85%E6%8B%AC%EF%BC%9A%E5%9F%BA%E7%A1%80%E6%AF%94%E7%8E%87%E3%80%81%E6%94%AF%E6%8C%81%E4%B8%8E%E5%8F%8D%E5%AF%B9%E7%9A%84%E5%85%B3%E9%94%AE%E8%AF%81%E6%8D%AE%E3%80%81%E6%88%91%E7%9A%84%E6%A6%82%E7%8E%87%E4%BC%B0%E8%AE%A1%E3%80%81%E5%B8%82%E5%9C%BA%E4%BB%B7%E6%A0%BC%E3%80%81%E6%89%A3%E9%99%A4%202%25%20%E6%89%8B%E7%BB%AD%E8%B4%B9%E5%90%8E%E7%9A%84%E4%BC%98%E5%8A%BF%EF%BC%8C%E4%BB%A5%E5%8F%8A%E5%9C%A8%201%2C000%20%E7%BE%8E%E5%85%83%E8%B5%84%E9%87%91%E4%B8%8B%E6%8C%89%E5%9B%9B%E5%88%86%E4%B9%8B%E4%B8%80%E5%87%AF%E5%88%A9%E5%87%86%E5%88%99%E8%AE%A1%E7%AE%97%E7%9A%84%E4%BB%93%E4%BD%8D%E3%80%82%E7%84%B6%E5%90%8E%EF%BC%8C%E8%AF%B7%E7%94%A8%E4%BD%A0%E9%80%89%E6%8B%A9%E7%9A%84%E5%81%87%E6%83%B3%E4%BA%8B%E4%BB%B6%E5%B8%A6%E6%88%91%E9%80%90%E6%AD%A5%E5%AE%8C%E6%88%90%E8%BF%99%E4%BB%BD%E5%B7%A5%E4%BD%9C%E8%A1%A8%EF%BC%8C%E5%B9%B6%E9%80%9A%E8%BF%87%205%20%E4%B8%AA%E7%BB%83%E4%B9%A0%E9%97%AE%E9%A2%98%E8%AF%84%E4%BC%B0%E6%88%91%E7%9A%84%E6%A0%A1%E5%87%86%E6%83%85%E5%86%B5%E3%80%82)

> [!CAUTION]
> 请确认你所在地允许交易预测市场。切勿利用你无权使用的信息进行交易。

> [!TIP]
> **喜欢这些内容吗？** 我几乎每天都会在 𝕏 上发布新的免费量化 / AI 交易资源。  
> [![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 在 **[hft.md](https://hft.md)** 学习 3D 数学

---

<div align="center">

**[🗺️ 学习路线图](../learning-map/README.md)** · **[🏠 首页](../README.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 用 ChatGPT 交易](../chatgpt/README.md)**

[![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>由 <a href="https://x.com/waveking1314">@waveking1314</a> 制作 · 在 <a href="https://hft.md">hft.md</a> 学习数学 · 仅供教育用途，不构成投资建议</sub>

</div>
