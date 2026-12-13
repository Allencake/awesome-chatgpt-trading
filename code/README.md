<a id="-runnable-code"></a>
# 🧪 可运行代码

13 个小巧易读的 Python 回测，共用一个诚实的回测引擎 [`qtlib.py`](qtlib.py)。每个脚本都：

- ✅ 在信号出现后的**下一根 bar 收盘时**交易（`lag=1`：周一发出信号，周二收盘成交，并从周三的收益开始计入），因此不存在前视偏差
- ✅ 股票按 252 天、加密货币按 365 天进行年化（根据日期自动识别）
- ✅ 每笔交易都计入**成本**（默认 10 bps；加密货币为 20 bps）
- ✅ 输出**完整样本和未触碰的最后 30% 留出集**的净值及毛收益统计
- ✅ 可通过 `--synthetic` **离线运行**（使用随机数据，因此好的策略也不应显得特别出色）
- ✅ 可通过 `--plot` 保存权益曲线

<a id="setup-2-minutes"></a>
## 环境设置（2 分钟）

```bash
git clone https://github.com/Allencake/awesome-chatgpt-trading
cd awesome-chatgpt-trading
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r code/requirements.txt
python code/strategies/time_series_momentum.py --synthetic
```

然后试试真实数据（从 Yahoo Finance 下载）：`python code/strategies/time_series_momentum.py`

**▶ 在 Codex 中运行**（在仓库目录中，`git clone` 之后）：

```bash
codex "运行 code/strategies 中的每个脚本，并传入 --synthetic；将各脚本在完整样本上的净 Sharpe 和最大回撤汇总成一张表，并解释为什么随机数据上的结果应接近于零。然后挑出在随机数据上表现最好的脚本，检查这是 bug 还是偶然现象。"
```

<a id="the-scripts"></a>
## 脚本列表

| 脚本 | 策略 | 指南 |
|---|---|---|
| [momentum_cross_sectional.py](strategies/momentum_cross_sectional.py) | 行业 ETF 的 12-1 动量，多空策略 | [指南](../strategies/equities/cross-sectional-momentum.md) |
| [short_term_reversal.py](strategies/short_term_reversal.py) | 每周做多输家、做空赢家：看看成本如何吞噬收益 | [指南](../strategies/equities/short-term-reversal.md) |
| [low_volatility.py](strategies/low_volatility.py) | 持有波动率最低的 30% 股票 | [指南](../strategies/equities/low-volatility.md) |
| [betting_against_beta.py](strategies/betting_against_beta.py) | Beta 中性：做多低 beta、做空高 beta | [指南](../strategies/equities/betting-against-beta.md) |
| [pairs_trading.py](strategies/pairs_trading.py) | 滚动对冲比率 + z-score 入场/离场 | [指南](../strategies/equities/pairs-trading.md) |
| [turn_of_month.py](strategies/turn_of_month.py) | 只在月末附近持有指数 | [指南](../strategies/equities/turn-of-the-month.md) |
| [overnight_vs_intraday.py](strategies/overnight_vs_intraday.py) | 收益来自哪里：夜间还是日间？ | [指南](../strategies/equities/overnight-vs-intraday.md) |
| [time_series_momentum.py](strategies/time_series_momentum.py) | 跨 10 类资产进行趋势跟踪，按波动率调整仓位 | [指南](../strategies/multi-asset/time-series-momentum.md) |
| [gtaa_trend_filter.py](strategies/gtaa_trend_filter.py) | 5 类资产，采用 10 个月移动平均过滤 | [指南](../strategies/multi-asset/trend-filter-asset-allocation.md) |
| [dual_momentum.py](strategies/dual_momentum.py) | 美国股票与国际股票择优，否则持有债券 | [指南](../strategies/multi-asset/dual-momentum.md) |
| [risk_parity.py](strategies/risk_parity.py) | 反波动率权重，对比 60/40 | [指南](../strategies/multi-asset/risk-parity.md) |
| [volatility_targeting.py](strategies/volatility_targeting.py) | 对单一资产维持恒定风险敞口 | [指南](../strategies/multi-asset/volatility-targeting.md) |
| [crypto_trend.py](strategies/crypto_trend.py) | BTC/ETH 高于其 50 日均线时持有，按波动率调整仓位 | [指南](../strategies/crypto/crypto-trend-following.md) |

每个脚本都接受 `--tickers`、`--start`、`--end`、`--cost-bps`、`--synthetic`、`--plot`，以及各自的参数（运行 `--help` 可查看）。

<a id="write-your-own"></a>
## 编写自己的策略

```python
import sys, pathlib; sys.path.insert(0, str(pathlib.Path(__file__).resolve().parents[1]))
from qtlib import base_args, load_prices, backtest, report, rebalance_monthly

a = base_args("my idea", ["SPY", "TLT", "GLD"]).parse_args()
px = load_prices(a.tickers, a.start, a.end, a.synthetic)
signal = (px > px.rolling(200).mean()).astype(float)        # 你的规则，只使用过去的数据
weights = rebalance_monthly(signal / len(a.tickers))
report(backtest(px, weights, a.cost_bps), "my idea")
```

也可以让 Codex 来做（在仓库目录中）：

```bash
codex "阅读 backtesting/checklist.md 和 code/qtlib.py。将这个想法整理成一页规格说明，按照其他脚本的风格在 code/strategies/ 中实现为一个新脚本，先用 --synthetic 运行，再用真实数据运行，并列出它未通过的每一项检查清单内容：<用一句话描述你的想法>"
```

<a id="limits-on-purpose"></a>
## 有意设置的限制

这是一个**教学用引擎**：日线 bar，收盘到收盘成交，采用简单的成本模型，不按交易规模模拟滑点，使用存在幸存者偏差的免费 Yahoo 数据。严肃研究请改用 [tools](../tools/README.md) 中的框架，并阅读[回测陷阱](../backtesting/pitfalls.md)。

> [!TIP]
> **觉得有用吗？** 我几乎每天都会在 𝕏 发布新的免费量化 / AI 交易资源。  
> [![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 3D 数学内容见 **[hft.md](https://hft.md)**

---

<div align="center">

**[🗺️ 学习路线图](../learning-map/README.md)** · **[🏠 首页](../README.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 用 ChatGPT 进行交易](../chatgpt/README.md)**

[![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>由 <a href="https://x.com/waveking1314">@waveking1314</a> 制作 · 在 <a href="https://hft.md">hft.md</a> 学习数学 · 仅供学习，不构成投资建议</sub>


</div>
