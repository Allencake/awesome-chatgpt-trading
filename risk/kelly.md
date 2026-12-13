<sub>[风险](README.md)</sub>

<a id="-the-kelly-criterion"></a>
# 🎯 凯利准则

有优势时，你应该拿多少本金去下注？下注太少，增长会很慢；下注太多，即使有优势也可能破产。凯利准则给出的是长期增长率最大化时的下注比例。

<a id="the-formula"></a>
## 公式

对于一笔下注，赢时按下注额获得 b 倍收益，概率为 p；输时损失下注本金，概率为 q = 1 − p：

> **f\* = p − q / b**

对于均值超额收益为 μ、波动率为 σ 的连续收益：

> **f\* ≈ μ / σ²**   （增长率最优投资组合的 Sharpe 版本：杠杆 ≈ Sharpe / σ）

<a id="worked-example"></a>
## 示例

胜率 55%，赔率为 1:1（b = 1）→ f\* = 0.55 − 0.45 / 1 = **每次下注使用本金的 10%**。

策略的超额收益为 8%，波动率为 16% → f\* ≈ 0.08 / 0.16² = **3.1 倍杠杆**。这个数字正说明了满凯利有多危险。

<a id="why-practitioners-use-half-kelly-or-less"></a>
## 为什么实践中使用半凯利（或更低）

- **你的优势估计有误。** 高估优势会导致凯利下注过重，后果可能非常严重。下注偏轻只会损失一部分增长。
- **回撤很大。** 使用满凯利时，某个时点本金减半的概率大约为 50%。
- **半凯利**能保留约 75% 的增长率，同时大幅降低回撤。

| 凯利比例 | 增长率（相对满凯利） | 波动率（相对满凯利） |
|---|---|---|
| 0.25 | ~44% | 25% |
| 0.5 | ~75% | 50% |
| 1.0 | 100% | 100% |
| 2.0 | **0%**（增长消失） | 200% |

下注比例达到凯利比例的 **两倍**，长期增长率就会降为零；再往上，即使有正优势，也必然破产。

📘 互动内容：[第 20 课 · 凯利准则（3D）](https://hft.md/learn/kelly/) · [凯利公式](https://hft.md/formulas/risk/kelly-criterion/) · [破产风险](https://hft.md/formulas/risk/risk-of-ruin/)

[![向 ChatGPT 提问](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E7%94%A8%20Python%20%E4%B8%BA%E6%88%91%E6%A8%A1%E6%8B%9F%E5%87%AF%E5%88%A9%E5%87%86%E5%88%99%EF%BC%9A%E8%83%9C%E7%8E%87%E4%B8%BA%2055%25%E3%80%81%E8%B5%94%E7%8E%87%E4%B8%BA%201%3A1%20%E7%9A%84%E4%B8%8B%E6%B3%A8%EF%BC%8C%E5%85%B1%E4%B8%8B%E6%B3%A8%201%2C000%20%E6%AC%A1%EF%BC%8C%E6%A8%A1%E6%8B%9F%202%2C000%20%E6%9D%A1%E8%B7%AF%E5%BE%84%EF%BC%8C%E4%B8%8B%E6%B3%A8%E6%AF%94%E4%BE%8B%E5%88%86%E5%88%AB%E4%B8%BA%E5%87%AF%E5%88%A9%E6%AF%94%E4%BE%8B%E7%9A%84%200.25%20%E5%80%8D%E3%80%810.5%20%E5%80%8D%E3%80%811%20%E5%80%8D%E5%92%8C%202%20%E5%80%8D%E3%80%82%E7%BB%98%E5%88%B6%E8%B4%A2%E5%AF%8C%E4%B8%AD%E4%BD%8D%E6%95%B0%E5%92%8C%E7%AC%AC%205%20%E7%99%BE%E5%88%86%E4%BD%8D%E6%95%B0%EF%BC%8C%E6%8A%A5%E5%91%8A%E6%AF%8F%E7%A7%8D%E6%AF%94%E4%BE%8B%E4%B8%8B%E5%87%BA%E7%8E%B0%2050%25%20%E5%9B%9E%E6%92%A4%E7%9A%84%E6%A6%82%E7%8E%87%EF%BC%8C%E5%B9%B6%E7%94%A8%E9%80%9A%E4%BF%97%E8%8B%B1%E8%AF%AD%E8%A7%A3%E9%87%8A%E7%BB%93%E6%9E%9C%E3%80%82)

<a id="where-it-shows-up"></a>
## 应用场景

- [预测市场](../onchain/prediction-markets.md)中的仓位规模（根据你的概率优势使用分数凯利）
- [风险平价](../strategies/multi-asset/risk-parity.md)中的杠杆决策
- 经典面试题：参见[hft.md题库](https://hft.md/questions/)

> [!TIP]
> **喜欢这些内容吗？** 我几乎每天都会在 𝕏 发布免费的量化 / AI 交易资源。  
> [![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 在 **[hft.md](https://hft.md)** 用 3D 学数学

---

<div align="center">

**[🗺️ 学习地图](../learning-map/README.md)** · **[🏠 首页](../README.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 用 ChatGPT 交易](../chatgpt/README.md)**

[![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>由 <a href="https://x.com/waveking1314">@waveking1314</a> 制作 · 在 <a href="https://hft.md">hft.md</a> 学习数学 · 仅供教育用途，不构成财务建议</sub>

</div>
