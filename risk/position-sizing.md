<sub>[风险](README.md)</sub>

<a id="-position-sizing"></a>
# 📐 仓位规模

即使信号完全相同，仅仅因为仓位大小不同，两位交易者最终的结果也可能截然不同。

<a id="1-fixed-fractional-risk-per-trade"></a>
## 1. 固定比例法（每笔交易风险）

每笔交易都按固定的权益百分比承担风险，风险金额按止损触发时的亏损计算。

> **仓位 =（权益 × 风险比例）/（入场价 − 止损价）**

例如：账户有 $20,000，风险比例为 1%，即风险金额为 $200。以 $50 买入，止损价为 $46 → 每股风险 $4 → **50 股**。

系统化策略每笔交易的常见风险比例：0.25–1%。

<a id="2-volatility-sizing-risk-parity-per-position"></a>
## 2. 波动率仓位法（单个仓位风险平价）

让每个仓位承担相同的预期波动率，而不是投入相同的美元金额。

> **权重 = 目标波动率 / 资产波动率**

例如：每个仓位的目标年化波动率为 10%。债券波动率为 6% → 权重 1.67（需要杠杆），也可以封顶为 1；Bitcoin 波动率为 60% → 权重 0.17。[时间序列动量](../strategies/multi-asset/time-series-momentum.md)和[风险平价](../strategies/multi-asset/risk-parity.md)就是用这种方式确定仓位。

📘 [EWMA 波动率](https://hft.md/formulas/time-series/ewma-volatility/) · [波动率缩放](https://hft.md/formulas/time-series/volatility-scaling/)

<a id="3-atr-based-stops-and-sizes"></a>
## 3. 基于 ATR 的止损和仓位

真实波幅均值（ATR）衡量包含跳空在内的典型日内波动。将止损设在 k × ATR（例如 2 ATR），再用固定比例公式计算仓位，就能自动缩小高波动市场中的仓位。

<a id="4-volatility-targeting-the-whole-portfolio"></a>
## 4. 整体投资组合的波动率目标

调整整个投资组合的规模，使其估算波动率保持在目标附近（例如 10–15%）。参见[波动率管理型投资组合](../strategies/multi-asset/volatility-targeting.md)，并运行 `python code/strategies/volatility_targeting.py`。

<a id="5-kelly-and-why-you-shouldnt-use-full-kelly"></a>
## 5. Kelly（以及为什么不该用满仓 Kelly）

这是数学上增长最优的仓位规模，但回撤会非常惨烈，而且对优势估计中的误差极其敏感。请阅读 [Kelly 页面](kelly.md)。

<a id="portfolio-level-limits"></a>
## 投资组合层面的限制

| 限制项 | 合理的初始设置 |
|---|---|
| 单笔交易最大风险 | 权益的 0.5–1% |
| 单日最大亏损 | 2–3% → 当天停止交易 |
| 单个仓位最大规模 | 权益的 10–20%（不加杠杆） |
| 总杠杆上限 | 实盘满一年之前为 1–2× |
| 复盘前的最大回撤 | 15–20% → 停止交易、复盘并调整仓位 |

[![向 ChatGPT 提问](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E7%94%A8%20Python%20%E4%B8%BA%E6%88%91%E5%86%99%E4%B8%80%E4%B8%AA%E4%BB%93%E4%BD%8D%E8%AE%A1%E7%AE%97%E5%99%A8%EF%BC%8C%E8%BE%93%E5%85%A5%E5%8C%85%E6%8B%AC%E6%9D%83%E7%9B%8A%E3%80%81%E9%A3%8E%E9%99%A9%E7%99%BE%E5%88%86%E6%AF%94%E3%80%81%E5%85%A5%E5%9C%BA%E4%BB%B7%E3%80%81%E6%AD%A2%E6%8D%9F%E4%BB%B7%EF%BC%8C%E4%BB%A5%E5%8F%8A%E5%8F%AF%E9%80%89%E7%9A%84%20ATR%20%E5%92%8C%E7%9B%AE%E6%A0%87%E6%B3%A2%E5%8A%A8%E7%8E%87%E7%9A%84%E5%8F%82%E6%95%B0%E3%80%82%E5%B9%B6%E8%AE%A9%E5%AE%83%E5%B9%B6%E6%8E%92%E6%89%93%E5%8D%B0%E5%9B%BA%E5%AE%9A%E6%AF%94%E4%BE%8B%E6%B3%95%E3%80%81ATR%20%E6%AD%A2%E6%8D%9F%E6%B3%95%E3%80%81%E6%B3%A2%E5%8A%A8%E7%8E%87%E7%9B%AE%E6%A0%87%E6%B3%95%E5%92%8C%E5%8D%8A%20Kelly%20%E6%B3%95%E4%B8%8B%E7%9A%84%E4%BB%93%E4%BD%8D%E5%A4%A7%E5%B0%8F%EF%BC%8C%E5%B9%B6%E5%88%97%E5%87%BA%E6%AF%8F%E7%A7%8D%E6%96%B9%E6%B3%95%E4%B8%8B%E8%A7%A6%E5%8F%91%E6%AD%A2%E6%8D%9F%E6%97%B6%E7%9A%84%E7%BE%8E%E5%85%83%E4%BA%8F%E6%8D%9F%E3%80%82%E8%AF%B7%E6%B7%BB%E5%8A%A0%E8%BE%93%E5%85%A5%E6%A0%A1%E9%AA%8C%E5%92%8C%E6%B8%85%E6%99%B0%E7%9A%84%E6%B3%A8%E9%87%8A%E3%80%82)

🧰 在 Codex 中：将上面的提示作为任务运行，生成一个可供测试的计算器文件；也可以查看[交易领域的 ChatGPT](../chatgpt/README.md)中的仓库技能。

> [!TIP]
> **喜欢这里的内容吗？** 我几乎每天都会在 𝕏 上发布免费的量化 / AI 交易资源。  
> [![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 通过 **[hft.md](https://hft.md)** 学习 3D 数学

---

<div align="center">

**[🗺️ 学习路线图](../learning-map/README.md)** · **[🏠 首页](../README.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 交易领域的 ChatGPT](../chatgpt/README.md)**

[![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>由 <a href="https://x.com/waveking1314">@waveking1314</a> 制作 · 在 <a href="https://hft.md">hft.md</a> 学习数学 · 仅供教育用途，不构成财务建议</sub>

</div>
