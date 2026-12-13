<sub>[策略](../README.md)</sub>

<a id="-market-microstructure--hft"></a>
# ⚡ 市场微观结构与高频交易

做市、订单流、执行与预测市场。

| 策略 | 一句话介绍 | 难度 | 代码 |
|---|---|---|---|
| [做市（Avellaneda–Stoikov）](market-making.md) | 双边报价，赚取价差并管理库存。 | 🔴 高级 | — |
| [订单流 / 订单簿失衡](order-book-imbalance.md) | 盘口顶部买压更强时，价格往往会随之上涨。 | 🔴 高级 | — |
| [最优执行（VWAP / 执行偏差）](optimal-execution.md) | 如何买入大额仓位，同时避免价格朝不利方向变动。 | 🟡 中级 | — |
| [预测市场错价](prediction-market-mispricing.md) | 价格代表概率：当你估计的概率更准确时就交易。 | 🟡 中级 | — |

[![询问 ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E6%88%91%E6%AD%A3%E5%9C%A8%E5%AD%A6%E4%B9%A0%E9%87%8F%E5%8C%96%E4%BA%A4%E6%98%93%E3%80%82%E4%BB%A5%E4%B8%8B%E6%98%AF%E5%B8%82%E5%9C%BA%E5%BE%AE%E8%A7%82%E7%BB%93%E6%9E%84%E4%B8%8E%E9%AB%98%E9%A2%91%E4%BA%A4%E6%98%93%E7%AD%96%E7%95%A5%E5%88%97%E8%A1%A8%EF%BC%9A%E5%81%9A%E5%B8%82%EF%BC%88Avellaneda%E2%80%93Stoikov%EF%BC%89%EF%BC%9B%E8%AE%A2%E5%8D%95%E6%B5%81%20%2F%20%E8%AE%A2%E5%8D%95%E7%B0%BF%E5%A4%B1%E8%A1%A1%EF%BC%9B%E6%9C%80%E4%BC%98%E6%89%A7%E8%A1%8C%EF%BC%88VWAP%20%2F%20%E6%89%A7%E8%A1%8C%E5%81%8F%E5%B7%AE%EF%BC%89%EF%BC%9B%E9%A2%84%E6%B5%8B%E5%B8%82%E5%9C%BA%E9%94%99%E4%BB%B7%E3%80%82%E8%AF%B7%E7%94%A8%E9%80%9A%E4%BF%97%E7%9A%84%E8%AF%AD%E8%A8%80%E8%AF%B4%E6%98%8E%E6%AF%8F%E7%A7%8D%E7%AD%96%E7%95%A5%E5%88%86%E5%B1%9E%E4%BA%8E%E5%93%AA%E7%B1%BB%EF%BC%88%E5%8A%A8%E9%87%8F%E3%80%81%E4%BB%B7%E5%80%BC%E3%80%81%E5%A5%97%E6%81%AF%E3%80%81%E9%A3%8E%E9%99%A9%E6%BA%A2%E4%BB%B7%E3%80%81%E5%A5%97%E5%88%A9%E3%80%81%E5%AD%A3%E8%8A%82%E6%80%A7%EF%BC%89%EF%BC%8C%E5%BB%BA%E8%AE%AE%E5%88%9D%E5%AD%A6%E8%80%85%E5%85%88%E5%AD%A6%E5%93%AA%E4%B8%A4%E7%A7%8D%E5%8F%8A%E5%85%B6%E5%8E%9F%E5%9B%A0%EF%BC%8C%E5%B9%B6%E7%BB%99%E6%88%91%E5%88%B6%E5%AE%9A%E4%B8%80%E4%B8%AA%E4%B8%A4%E5%91%A8%E5%AD%A6%E4%B9%A0%E8%AE%A1%E5%88%92%E3%80%82)

> [!TIP]
> **喜欢这些内容吗？** 我几乎每天都会在 𝕏 发布一份免费的量化 / AI 交易资源。  
> [![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 3D 数学见 **[hft.md](https://hft.md)**

---

<div align="center">

**[🗺️ 学习路线图](../../learning-map/README.md)** · **[🏠 首页](../../README.md)** · **[📈 策略](../../strategies/README.md)** · **[🤖 用 ChatGPT 交易](../../chatgpt/README.md)**

[![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>由 <a href="https://x.com/waveking1314">@waveking1314</a> 制作 · 在 <a href="https://hft.md">hft.md</a> 学习数学 · 仅供教育用途，不构成财务建议</sub>

</div>
