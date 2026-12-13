<sub>[风险](README.md)</sub>

<a id="-drawdowns--crashes"></a>
# 📉 回撤与崩盘

<a id="the-asymmetry-of-losses"></a>
## 亏损的不对称性

| 亏损 | 回本所需涨幅 |
|---|---|
| −10% | +11% |
| −20% | +25% |
| −30% | +43% |
| −50% | +100% |
| −75% | +300% |
| −90% | +900% |

> 回本所需涨幅 = 1 / (1 − 亏损幅度) − 1。📘 [亏损回本（3D）](https://hft.md/formulas/mental-math/loss-recovery/)

这就是为什么避免重大亏损比抓住大幅收益更重要。

<a id="crashes-every-systematic-trader-should-know"></a>
## 每位系统化交易者都应了解的市场崩盘

| 年份 | 事件 | 教训 |
|---|---|---|
| 1987 | 黑色星期一，标普单日下跌 −20% | 肥尾确实存在；“组合保险”加剧了抛售 |
| 1998 | LTCM 崩盘 | 杠杆 + 拥挤的收敛交易 + 相关性飙升 |
| 2007 | 量化地震（8月） | 拥挤的统计套利头寸同时去杠杆 |
| 2008 | 全球金融危机 | 套息交易和做空波动率策略崩盘；相关性 → 1 |
| 2009 | 动量崩盘 | 大幅下跌的股票猛烈反弹，冲击了空头部分 |
| 2010 | 闪电崩盘 | 流动性可能在几分钟内消失 |
| 2018 | Volmageddon（2月） | 做空 VIX 的产品在一天内损失了大部分价值 |
| 2020 | COVID 崩盘 | 有记录以来最快的熊市；债券也遭遇流动性紧缩 |
| 2022 | 股票和债券同步下跌；加密货币崩盘（Terra、FTX） | 60/40 组合和风险平价受重创；加密领域存在交易对手风险 |

<a id="how-the-pros-protect-themselves"></a>
## 专业机构如何保护自己

hft.md 的指南 **[顶级基金如何在崩盘中生存](https://hft.md/crash/)** 将其分为五个层次：控制仓位以求生存、风险均衡组合、趋势跟踪与波动率目标管理、用期权进行尾部对冲，以及将这些方法组合起来；指南还包含实时模型和自 1987 年以来的每次崩盘。

本仓库中的相关内容：
- **均衡风险：** [风险平价](../strategies/multi-asset/risk-parity.md)
- **动态调整：** [时间序列动量](../strategies/multi-asset/time-series-momentum.md)、[趋势过滤器](../strategies/multi-asset/trend-filter-asset-allocation.md)、[波动率目标管理](../strategies/multi-asset/volatility-targeting.md)
- **控制仓位：** [仓位管理](position-sizing.md)、[Kelly](kelly.md)

<a id="your-crash-drill"></a>
## 你的崩盘演练

[![向 ChatGPT 提问](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E4%B8%BA%E6%88%91%E7%9A%84%E6%8A%95%E8%B5%84%E7%BB%84%E5%90%88%E8%BF%9B%E8%A1%8C%E5%8E%8B%E5%8A%9B%E6%B5%8B%E8%AF%95%E3%80%82%E6%88%91%E4%BC%9A%E7%B2%98%E8%B4%B4%E6%88%91%E7%9A%84%E6%8C%81%E4%BB%93%EF%BC%88%E4%BB%A3%E7%A0%81%E3%80%81%E6%9D%83%E9%87%8D%E3%80%81%E5%A4%9A%E5%A4%B4%2F%E7%A9%BA%E5%A4%B4%EF%BC%89%E3%80%82%E8%AF%B7%E7%94%A8%E5%90%88%E7%90%86%E7%9A%84%E4%BB%A3%E7%94%A8%E6%B6%A8%E8%B7%8C%E5%B9%85%EF%BC%8C%E4%BC%B0%E7%AE%97%E4%BB%A5%E4%B8%8B%E6%AF%8F%E4%B8%AA%E5%8E%86%E5%8F%B2%E6%83%85%E6%99%AF%E4%B8%8B%E7%9A%84%E7%9B%88%E4%BA%8F%EF%BC%9A1987%E5%B9%B410%E6%9C%88%E3%80%812007%E5%B9%B48%E6%9C%88%E7%9A%84%E9%87%8F%E5%8C%96%E5%9C%B0%E9%9C%87%E3%80%812008%E5%B9%B49%E6%9C%88%E8%87%B310%E6%9C%88%E3%80%812018%E5%B9%B42%E6%9C%88%E7%9A%84Volmageddon%E3%80%812020%E5%B9%B43%E6%9C%88%E7%9A%84COVID%E5%B4%A9%E7%9B%98%E3%80%812022%E5%B9%B4%E7%9A%84%E5%88%A9%E7%8E%87%E5%86%B2%E5%87%BB%E3%80%82%E8%AF%B7%E7%94%A8%E8%A1%A8%E6%A0%BC%E5%B1%95%E7%A4%BA%E7%BB%93%E6%9E%9C%EF%BC%8C%E6%89%BE%E5%87%BA%E6%8D%9F%E5%A4%B1%E6%9C%80%E4%B8%A5%E9%87%8D%E7%9A%84%E6%83%85%E6%99%AF%EF%BC%8C%E5%B9%B6%E6%8F%90%E5%87%BA3%E4%B8%AA%E5%85%B7%E4%BD%93%E8%B0%83%E6%95%B4%E6%96%B9%E6%A1%88%E4%BB%A5%E5%87%8F%E5%B0%91%E6%9C%80%E5%A4%A7%E6%8D%9F%E5%A4%B1%E3%80%82%E7%AD%89%E6%88%91%E7%B2%98%E8%B4%B4%E6%8C%81%E4%BB%93%E3%80%82)

🧰 想把演练写成代码？把同样的任务交给 Codex，让它编写一个可以针对你的持仓反复运行的压力测试脚本。本仓库的 Codex 技能见[面向交易的 ChatGPT](../chatgpt/README.md)。

> [!TIP]
> **觉得内容有帮助？** 我几乎每天都会在 𝕏 发布免费的量化 / AI 交易资源。  
> [![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 3D 数学内容见 **[hft.md](https://hft.md)**

---

<div align="center">

**[🗺️ 学习路线图](../learning-map/README.md)** · **[🏠 首页](../README.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 面向交易的 ChatGPT](../chatgpt/README.md)**

[![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>由 <a href="https://x.com/waveking1314">@waveking1314</a> 制作 · 在 <a href="https://hft.md">hft.md</a> 学习数学 · 仅供教育用途，不构成财务建议</sub>

</div>
