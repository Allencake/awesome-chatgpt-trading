<sub>[链上量化](README.md)</sub>

<a id="-defi--amms-for-quants"></a>
# 🔄 面向量化交易者的 DeFi 与 AMM

<a id="constant-product-amms-x--y--k"></a>
## 恒定乘积 AMM（x · y = k）

Uniswap-v2 风格的资金池持有两种代币，储备量分别为 x 和 y，并保持两者乘积不变。价格为 y / x。买入代币 X 会减少 X、增加 Y，因此价格会沿曲线移动：大额交易会显著推动价格（**价格冲击**）。

**示例：**资金池中有 100 ETH 和 300,000 USDC（k = 30,000,000，价格为 3,000）。买入 10 ETH：新的 x = 90，新的 y = 30,000,000 / 90 ≈ 333,333 → 你需要支付约 33,333 USDC，平均价格为**每 ETH 3,333**，比初始价格高约 11%（未计入池子手续费）。

<a id="impermanent-loss-lps-are-short-volatility"></a>
## 无常损失（LP 做空波动率）

流动性提供者可以赚取手续费，但当价格变动时，相比单纯持有代币会蒙受损失，因为资金池会自动卖出表现较好的代币并买入表现较差的代币。

价格变动倍数为 r 时：**IL = 2√r / (1 + r) − 1**

| 价格变动 | 无常损失 |
|---|---|
| ±25% (r = 1.25) | −0.6% |
| 2× (r = 2) | −5.7% |
| 4× (r = 4) | −20% |

做 LP 在经济效果上类似于**卖出期权**：持续赚取手续费收入，但在大幅波动时会亏损。集中流动性 AMM（Uniswap v3 风格）会同时提高手续费收入和这种隐含的做空波动率敞口。

📘 用期权形式学习相同的数学：[Gamma](https://hft.md/formulas/options/gamma/) · [Gamma scalping](https://hft.md/formulas/options/gamma-scalping/) · 以及[波动率风险溢价](../strategies/options-volatility/volatility-risk-premium.md)

<a id="mev-maximal-extractable-value"></a>
## MEV（最大可提取价值）

由于待处理交易在被打包进区块前是可见的，区块构建者和机器人可以通过安排交易顺序获利：
- **套利：**让 DEX 价格与 CEX 价格重新对齐（有益于市场效率）
- **三明治攻击：**在大额兑换前买入，随后立即卖出（会让受害者付出高昂代价）
- **清算：**竞相清算抵押不足的贷款以获取奖励

可通过设置严格的滑点上限、使用私有交易中继，并拆分大额兑换来保护自己。

<a id="lending-markets--funding"></a>
## 借贷市场与资金费率

DeFi 借贷利率和永续合约资金费率，是加密市场中的利率套息形式，也是[资金费率策略](../strategies/crypto/funding-rate-basis.md)的基础。

[![向 ChatGPT 提问](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E7%94%A8%20Python%20%E7%BC%96%E5%86%99%E4%B8%80%E4%B8%AA%E7%A8%8B%E5%BA%8F%EF%BC%8C%E6%A8%A1%E6%8B%9F%E6%81%92%E5%AE%9A%E4%B9%98%E7%A7%AF%20AMM%20%E6%B5%81%E5%8A%A8%E6%80%A7%E5%A4%B4%E5%AF%B8%E5%9C%A8%E9%9A%8F%E6%9C%BA%E4%BB%B7%E6%A0%BC%E8%B7%AF%E5%BE%84%E4%B8%8B%E7%9A%84%E8%A1%A8%E7%8E%B0%EF%BC%9A%E8%B7%9F%E8%B8%AA%E8%B5%84%E9%87%91%E6%B1%A0%E5%82%A8%E5%A4%87%E3%80%81%E6%A0%B9%E6%8D%AE%E6%A8%A1%E6%8B%9F%E4%BA%A4%E6%98%93%E9%87%8F%E8%AE%A1%E7%AE%97%E6%AF%8F%E7%AC%94%E4%BA%A4%E6%98%93%E6%8C%89%200.3%25%20%E6%94%B6%E5%8F%96%E7%9A%84%E6%89%8B%E7%BB%AD%E8%B4%B9%E3%80%81%E7%9B%B8%E5%AF%B9%E4%BA%8E%E6%8C%81%E6%9C%89%E4%BB%A3%E5%B8%81%E7%9A%84%E6%97%A0%E5%B8%B8%E6%8D%9F%E5%A4%B1%E4%BB%A5%E5%8F%8A%E5%87%80%E7%9B%88%E4%BA%8F%E3%80%82%E7%84%B6%E5%90%8E%E8%A7%A3%E9%87%8A%E6%8F%90%E4%BE%9B%E6%B5%81%E5%8A%A8%E6%80%A7%E5%9C%A8%E4%BB%80%E4%B9%88%E6%83%85%E5%86%B5%E4%B8%8B%E6%9C%89%E5%88%A9%E5%8F%AF%E5%9B%BE%EF%BC%8C%E4%BB%A5%E5%8F%8A%E5%AE%83%E4%B8%BA%E4%BD%95%E7%B1%BB%E4%BC%BC%E4%BA%8E%E5%8D%96%E5%87%BA%E6%9C%9F%E6%9D%83%E3%80%82)

🧰 [DefiLlama](https://defillama.com/)（TVL、收益率、手续费） · quants.md 上的 [DexPaprika MCP](https://quants.md/mcps/dexpaprika-mcp/)（资金池和 DEX 交易；Codex 也可使用）

> [!TIP]
> **喜欢这些内容吗？**我几乎每天都会在 𝕏 发布一项免费的量化 / AI 交易资源。  
> [![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 在 **[hft.md](https://hft.md)** 学习 3D 数学

---

<div align="center">

**[🗺️ 学习路线图](../learning-map/README.md)** · **[🏠 首页](../README.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 用于交易的 ChatGPT](../chatgpt/README.md)**

[![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>由 <a href="https://x.com/waveking1314">@waveking1314</a> 制作 · 在 <a href="https://hft.md">hft.md</a> 学习数学 · 仅供学习，不构成投资建议</sub>

</div>
