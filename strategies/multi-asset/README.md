<sub>[策略](../README.md)</sub>

<a id="-multi-asset"></a>
# 🌍 多资产

跨资产类别进行配置、趋势跟踪和风险平衡。

| 策略 | 一句话说明 | 难度 | 代码 |
|---|---|---|---|
| [时间序列动量（趋势跟踪）](time-series-momentum.md) | 每个市场独立判断：上涨就做多，下跌就做空。 | 🟢 入门 | ✅ |
| [趋势过滤资产配置（10个月 SMA）](trend-filter-asset-allocation.md) | 只持有价格高于其10个月均线的资产类别。 | 🟢 入门 | ✅ |
| [双动量](dual-momentum.md) | 选出美国与全球股票中表现更强的一方，且只有跑赢现金时才买入。 | 🟢 入门 | ✅ |
| [价值 + 全市场动量](value-and-momentum-everywhere.md) | 在每个资产类别中结合低估值与趋势；两者可以相互对冲。 | 🟡 中级 | — |
| [风险平价](risk-parity.md) | 跨资产类别平衡风险，而不是平衡资金金额。 | 🟢 入门 | ✅ |
| [波动率管理型投资组合](volatility-targeting.md) | 市场剧烈波动时降低风险，市场平稳时提高风险。 | 🟢 入门 | ✅ |
| [万圣节效应（“五月卖出”）](halloween-sell-in-may.md) | 股票的大部分收益都来自11月至次年4月。 | 🟢 入门 | — |

[![向 ChatGPT 提问](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E6%88%91%20%E6%AD%A3%E5%9C%A8%E5%AD%A6%E4%B9%A0%E9%87%8F%E5%8C%96%E4%BA%A4%E6%98%93%E3%80%82%E4%BB%A5%E4%B8%8B%E6%98%AF%E5%A4%9A%E8%B5%84%E4%BA%A7%E7%AD%96%E7%95%A5%E5%88%97%E8%A1%A8%EF%BC%9A%E6%97%B6%E9%97%B4%E5%BA%8F%E5%88%97%E5%8A%A8%E9%87%8F%EF%BC%88%E8%B6%8B%E5%8A%BF%E8%B7%9F%E8%B8%AA%EF%BC%89%EF%BC%9B%E8%B6%8B%E5%8A%BF%E8%BF%87%E6%BB%A4%E8%B5%84%E4%BA%A7%E9%85%8D%E7%BD%AE%EF%BC%8810%E4%B8%AA%E6%9C%88%20SMA%EF%BC%89%EF%BC%9B%E5%8F%8C%E5%8A%A8%E9%87%8F%EF%BC%9B%E4%BB%B7%E5%80%BC%20%2B%20%E5%85%A8%E5%B8%82%E5%9C%BA%E5%8A%A8%E9%87%8F%EF%BC%9B%E9%A3%8E%E9%99%A9%E5%B9%B3%E4%BB%B7%EF%BC%9B%E6%B3%A2%E5%8A%A8%E7%8E%87%E7%AE%A1%E7%90%86%E5%9E%8B%E6%8A%95%E8%B5%84%E7%BB%84%E5%90%88%EF%BC%9B%E4%B8%87%E5%9C%A3%E8%8A%82%E6%95%88%E5%BA%94%EF%BC%88%E2%80%9C%E4%BA%94%E6%9C%88%E5%8D%96%E5%87%BA%E2%80%9D%EF%BC%89%E3%80%82%E8%AF%B7%E7%94%A8%E7%AE%80%E5%8D%95%E6%98%93%E6%87%82%E7%9A%84%E8%AF%AD%E8%A8%80%E8%AF%B4%E6%98%8E%E6%AF%8F%E7%A7%8D%E7%AD%96%E7%95%A5%E5%B1%9E%E4%BA%8E%E5%93%AA%E4%B8%80%E7%B1%BB%EF%BC%88%E5%8A%A8%E9%87%8F%E3%80%81%E4%BB%B7%E5%80%BC%E3%80%81%E5%A5%97%E5%88%A9%E3%80%81%E9%A3%8E%E9%99%A9%E6%BA%A2%E4%BB%B7%E3%80%81%E5%A5%97%E5%88%A9%E4%BA%A4%E6%98%93%E6%88%96%E5%AD%A3%E8%8A%82%E6%80%A7%EF%BC%89%EF%BC%8C%E5%88%9D%E5%AD%A6%E8%80%85%E5%BA%94%E8%AF%A5%E5%85%88%E5%AD%A6%E4%B9%A0%E5%93%AA%E4%B8%A4%E7%A7%8D%E4%BB%A5%E5%8F%8A%E5%8E%9F%E5%9B%A0%EF%BC%8C%E5%B9%B6%E7%BB%99%E6%88%91%E4%B8%80%E4%BB%BD%E4%B8%BA%E6%9C%9F%E4%B8%A4%E5%91%A8%E7%9A%84%E5%AD%A6%E4%B9%A0%E8%AE%A1%E5%88%92%E3%80%82)

> [!TIP]
> **喜欢这些内容吗？** 我几乎每天都会在 𝕏 上发布一项免费的量化 / AI 交易资源。  
> [![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 3D 数学见 **[hft.md](https://hft.md)**

---

<div align="center">

**[🗺️ 学习路线图](../../learning-map/README.md)** · **[🏠 首页](../../README.md)** · **[📈 策略](../../strategies/README.md)** · **[🤖 用 ChatGPT 进行交易](../../chatgpt/README.md)**

[![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>由 <a href="https://x.com/waveking1314">@waveking1314</a> 制作 · 在 <a href="https://hft.md">hft.md</a> 学习数学 · 仅供教育用途，不构成投资建议</sub>

</div>
