<sub>[回测](README.md)</sub>

<a id="-backtest-pre-flight-checklist"></a>
# ✅ 回测前检查清单

把这份清单复制到你的项目中，在相信结果之前如实逐项勾选。

<a id="hypothesis"></a>
### 假设
- [ ] 我在运行任何测试**之前**写下了想法及其经济学依据
- [ ] 我能说清楚交易对手是谁，以及他们为什么愿意承受亏损
- [ ] 参数采用整数/默认值，或仅根据训练数据选取

<a id="data"></a>
### 数据
- [ ] 价格已针对拆股和股息进行调整
- [ ] 投资标的范围按时点构建（包含已退市/失效的资产），或已注明存在的偏差
- [ ] 基本面/事件数据采用其**发布**日期
- [ ] 我绘制了原始数据，并检查了错误报价和数据缺口
- [ ] 所有资产的时间戳均已对齐（时区、市场收盘时间）

<a id="simulation"></a>
### 模拟
- [ ] 信号只使用过去的数据（滚动/扩展窗口）
- [ ] 交易在信号出现后的**下一根**K 线上执行
- [ ] 每笔交易都计入佣金 + 买卖价差 + 滑点
- [ ] 做空需支付借券费；杠杆/永续合约需支付资金费率
- [ ] 持仓规模相对于日成交量而言切实可行
- [ ] 限价单只有在价格实际穿过限价时才成交

<a id="evaluation"></a>
### 评估
- [ ] 我同时报告扣费后**和**扣费前的结果
- [ ] 我留出了一份未触碰的样本外数据，并且只查看过一次
- [ ] t 统计量 ≥ 2（若尝试了多个变体，则 ≥ 3），并且我统计了变体数量
- [ ] 结果在不同子期间和相邻参数下都成立（呈平台状，而非尖峰）
- [ ] 我检查了 beta/因子敞口，确认所谓的“alpha”不只是市场敞口
- [ ] 最大回撤和水下时间都在我实际能够承受的范围内
- [ ] 成本翻倍也不会抹掉优势
- [ ] 策略在随机数据上**不会**表现得很好（`--synthetic`）

<a id="before-paper-trading"></a>
### 模拟交易前
- [ ] 已制定书面的停用规则（最大回撤、每日最大亏损、哪些情况能证明我错了）
- [ ] 已确定仓位规模规则（[仓位规模指南](../risk/position-sizing.md)）
- [ ] 如果 Codex 或其他代理能够访问经纪商，已安装防护措施（[防护措施](../chatgpt/guardrails.md)）

**▶ 在 Codex 中运行**（在仓库文件夹中，`git clone` 之后）：

```bash
codex "阅读 backtesting/checklist.md。然后对照清单中的每一项审查 code/strategies/momentum_cross_sectional.py，标记为通过 / 未通过 / 不适用，并用一句话说明理由；对每个未通过项提出具体的代码修改建议。"
```

> [!TIP]
> **觉得有帮助吗？** 我几乎每天都会在 𝕏 上发布免费的量化/AI 交易资源。  
> [![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 通过 **[hft.md](https://hft.md)** 学习 3D 数学

---

<div align="center">

**[🗺️ 学习路线图](../learning-map/README.md)** · **[🏠 首页](../README.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 用于交易的 ChatGPT](../chatgpt/README.md)**

[![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>由 <a href="https://x.com/waveking1314">@waveking1314</a> 制作 · 在 <a href="https://hft.md">hft.md</a> 学习数学 · 仅供教育用途，不构成投资建议</sub>

</div>
