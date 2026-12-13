<sub>[用于交易的 ChatGPT](README.md)</sub>

<a id="-mcp-servers-skills--agents-for-trading"></a>
# 🧩 用于交易的 MCP 服务器、技能与智能体

Codex 的能力来自三方面：**MCP 服务器**（实时数据和券商连接）、**技能**（打包好的专业知识，例如本仓库中的六项技能）以及**自定义智能体**（可交由它处理工作的专业审查者）。本页介绍如何分别设置它们，并采用 Codex 官方文档中的准确文件路径和格式。如需查看大型交易 MCP 服务器目录，以及每个服务器可能如何影响你的资金，请参阅 **[quants.md/mcps](https://quants.md/mcps/)** 和 **[quants.md/brokers](https://quants.md/brokers/)**。

**资金风险标记：** 🟢 只读 · 🟡 先用模拟交易 · 🔴 可进行实盘交易

> [!IMPORTANT]
> 添加任何标记为 🔴 的工具前，请先搭建[安全护栏](guardrails.md)。

---

<a id="-mcp-servers-in-codex"></a>
## 🔌 Codex 中的 MCP 服务器

Codex 将 MCP 配置保存在 `config.toml` 中。默认路径是 `~/.codex/config.toml`，也可以在项目文件夹中使用 `.codex/config.toml`，将 MCP 服务器的配置限定在单个项目内（仅限受信任的项目）。每个服务器都使用独立的 `[mcp_servers.<server-name>]` 表。以下示例摘自 Codex 文档：

```toml
# ~/.codex/config.toml  (或项目中的 .codex/config.toml)
[mcp_servers.context7]
command = "npx"
args = ["-y", "@upstash/context7-mcp"]
```

你也可以在终端中添加服务器，Codex 会替你写入相同的配置：

```bash
codex mcp add context7 -- npx -y @upstash/context7-mcp
codex mcp list        # 查看已配置的服务器
```

在 Codex 会话中，输入 `/mcp` 可查看当前启用的服务器。下方的数据服务器都可以用相同方式配置：从服务器自己的 README 中获取启动命令，并将 API 密钥放在环境变量中，绝不要提交在配置文件里。

来源：[Codex 文档：Model Context Protocol](https://learn.chatgpt.com/docs/extend/mcp?surface=cli)

<a id="-data-start-here-all-read-only"></a>
## 📡 数据（从这里开始：全部只读）

| 工具 | 可获取的数据 | 标记 |
|---|---|---|
| [Alpha Vantage MCP](https://quants.md/mcps/alpha-vantage-mcp/) | 股票、含希腊字母指标的期权、基本面、外汇、加密货币、技术指标、宏观数据；提供免费密钥 | 🟢 |
| [Financial Datasets MCP](https://quants.md/mcps/financial-datasets-mcp-server/) | 3 万多种股票代码对应的价格、财报和申报文件 | 🟢 |
| [Massive（原 Polygon）MCP](https://quants.md/mcps/mcp-massive/) | 股票、期权、外汇、加密货币、期货、新闻 | 🟢 |
| [yahoo-finance-mcp](https://quants.md/mcps/yahoo-finance-mcp/) | 免费的 Yahoo 数据：价格、财报、期权、新闻 | 🟢 |
| [FRED MCP](https://quants.md/mcps/fred-mcp-server/) | 80 多万条宏观数据序列，可用于市场状态和利率研究 | 🟢 |
| [SEC EDGAR MCP](https://quants.md/mcps/sec-edgar-mcp/) | 申报文件、XBRL 财务数据、内部人交易 | 🟢 |
| [CoinGecko MCP](https://quants.md/mcps/coingecko-mcp/) | 无需密钥即可获取加密货币价格和市场数据，是最简单的加密货币入门选择 | 🟢 |
| [DexPaprika MCP](https://quants.md/mcps/dexpaprika-mcp/) | 跨 30 多条链的 DEX 交易、资金池和代币数据，无需密钥 | 🟢 |
| [Bitquery MCP](https://quants.md/mcps/bitquery-mcp/) | 链上交易分析，包括 Hyperliquid 和 Polymarket 的资金流 | 🟢 |
| [0xArchive MCP](https://quants.md/mcps/0xarchive-mcp/) | Hyperliquid/Lighter 的历史订单簿、交易和资金费率 | 🟢 |
| [hedge-fund-tracker](https://quants.md/mcps/hedge-fund-tracker/) | 附带摘要的 13F/13D 申报文件 | 🟢 |

<a id="-brokers--venues-paper-first"></a>
## 🏦 券商与交易平台（先用模拟交易！）

| 交易平台 | quants.md 页面 | 说明 |
|---|---|---|
| Alpaca（美国） | [Alpaca 工具](https://quants.md/brokers/alpaca/) | 免费模拟账户：最适合入门 |
| Interactive Brokers（全球） | [IBKR 工具](https://quants.md/brokers/interactive-brokers/) | 官方连接器和社区服务器 |
| Zerodha（印度） | [Zerodha 工具](https://quants.md/brokers/zerodha/) | Kite MCP：持仓、订单、报价 |
| QuantConnect | [QuantConnect 工具](https://quants.md/brokers/quantconnect/) | 从 Codex 运行 LEAN 回测 |
| TradingView | [TradingView 工具](https://quants.md/brokers/tradingview/) | 编译 Pine Script、运行指标 |
| CCXT（100 多家加密货币交易所） | [CCXT 工具](https://quants.md/brokers/ccxt/) | 密钥保留在本地；实盘交易需主动启用并设置上限 |
| Hyperliquid | [Hyperliquid 工具](https://quants.md/brokers/hyperliquid/) | 链上永续合约 |
| Polymarket / Kalshi | [Polymarket](https://quants.md/brokers/polymarket/) · [Kalshi](https://quants.md/brokers/kalshi/) | 预测市场 |
| 所有券商 | [quants.md/brokers](https://quants.md/brokers/) | 24 个交易平台 |

<a id="-skills"></a>
## 🧠 技能

技能是一个包含 `SKILL.md` 文件的文件夹（也可以附带脚本和参考资料）。`SKILL.md` 的 front matter 中必须包含 `name` 和 `description`，后面再写具体指令。对于代码仓库，Codex 会从当前工作目录逐级向上扫描到仓库根目录，并查找每层目录中的 `.agents/skills`。个人技能存放在 `$HOME/.agents/skills`。

**如何使用：**在 Codex CLI 或 IDE 扩展中输入 `$` 来调用技能，或运行 `/skills` 从列表中选择。任务符合某个技能的描述时，Codex 也可以自行选择该技能。在 ChatGPT 中，输入 `@` 来选择技能。

本仓库附带六项技能，位于 [`.agents/skills/`](../.agents/skills/)：

| 技能 | 用途 | 标记 |
|---|---|---|
| [`$learn`](../.agents/skills/learn/SKILL.md) | 获得专属导师评估你的水平，并带你沿学习路线逐步学习 | 🟢 |
| [`$explain <strategy>`](../.agents/skills/explain/SKILL.md) | 通过数值示例、模拟运行和测验，理解任意策略页面 | 🟢 |
| [`$backtest <idea>`](../.agents/skills/backtest/SKILL.md) | 将想法转成规格，并使用 `code/qtlib.py` 进行诚实的回测 | 🟢 |
| [`$quiz <topic>`](../.agents/skills/quiz/SKILL.md) | 练习面试题，共 8 题，难度由易到难 | 🟢 |
| [`$critique <file>`](../.agents/skills/critique/SKILL.md) | 对回测或规格进行严苛审查，并给出通过、修改或拒绝的结论 | 🟢 |
| [`$desk <ticker>`](../.agents/skills/desk/SKILL.md) | 针对单个股票代码运行交易台流程：GPT-6.3 Astra 制定计划、回测、委员会讨论、给出结论并下模拟订单 | 🟢 |

按相同格式编写自己的技能：

```markdown
---
name: honest-backtest
description: 在每次回测中强制使用下一根 K 线成交、计入成本、采用时点可得的股票池，并保留样本外数据。编写或审查回测代码时使用。
---

1. 信号只能使用当时可获得的数据。交易在下一根 K 线上执行。
2. 每笔交易都要计入成本。报告扣费前和扣费后的结果。
3. 保留一份未触碰的样本外数据，并单独报告结果。
```

来源：[Codex 文档：构建技能](https://learn.chatgpt.com/docs/build-skills)

<a id="-custom-agents-subagents"></a>
## 🕵️ 自定义智能体（子智能体）

Codex 可以把任务中的部分工作交给子智能体，并自行处理协同流程：启动子智能体、分派后续指令、等待结果并关闭会话。你可以将**自定义智能体**定义为独立的 TOML 文件，每个文件定义一个智能体：

- 项目级智能体放在项目的 `.codex/agents/` 中
- 个人智能体放在 `~/.codex/agents/` 中

每个自定义智能体文件都必须定义 `name`、`description` 和 `developer_instructions`。`model` 和 `model_reasoning_effort` 等键为可选项。

**示例：回测怀疑论者。**保存为 `.codex/agents/skeptic.toml`：

```toml
name = "skeptic"
description = "严苛审查回测和策略规格。每次回测后、模拟交易前使用。"
developer_instructions = """
你是一家量化基金的怀疑论者型投资组合经理，见过数百个回测在实盘中失效。
阅读策略代码、规格说明和 backtesting/pitfalls.md。
排查前视偏差、幸存者偏差、成本遗漏、不可能的成交、过拟合、对市场状态的依赖和隐藏的 beta 暴露。
引用准确的行号。运行代码获取数值，绝不可编造结果。
输出：结论（通过 / 修改 / 拒绝）、按严重程度排序的前 5 个问题及各自的修复办法，以及接下来要运行的 3 项测试。
你只做审查。绝不编辑文件，也绝不调用券商或交易所工具。
"""
```

然后向 Codex 提出请求：*“让 skeptic 智能体审查 `code/strategies/dual_momentum.py` 并汇报结果。”* 没有编写这段代码的新智能体，通常能做出更好的审查。

来源：[Codex 文档：子智能体](https://learn.chatgpt.com/docs/agent-configuration/subagents)

<a id="-what-about-hooks"></a>
## 🪝 Hooks 有什么用？

Codex 也支持 hooks（例如，在调用工具前运行检查），其配置方式见 [Codex hooks 文档](https://learn.chatgpt.com/docs/hooks)。Hooks 可以作为额外的防护层，但**不要依赖它们来保障资金安全**：仅限模拟交易的开关、订单规模上限和紧急停止开关，都应写在你自己的订单代码中。请参阅[安全护栏](guardrails.md)。

<a id="more"></a>
## 更多内容

- 通过 3D 内容学习策略背后的数学：[hft.md](https://hft.md)
- 315 个供 Grok 使用的交易机器人，可供比较：[hft.md/grok-bots](https://hft.md/grok-bots/)
- GitHub 上的 1,569 条 AI 交易提示词和技能：[hft.md/prompts](https://hft.md/prompts/)

[![向 ChatGPT 提问](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E6%88%91%E6%83%B3%E4%B8%BA%E4%BA%A4%E6%98%93%E7%A0%94%E7%A9%B6%E9%85%8D%E7%BD%AECodex%E3%80%82%E6%88%91%E7%9A%84%E5%B8%82%E5%9C%BA%E6%98%AF%5B%E7%BE%8E%E8%82%A1%20%2F%20%E5%8D%B0%E5%BA%A6%E8%82%A1%20%2F%20%E5%8A%A0%E5%AF%86%E8%B4%A7%E5%B8%81%20%2F%20%E9%A2%84%E6%B5%8B%E5%B8%82%E5%9C%BA%5D%EF%BC%8C%E6%88%91%E5%8F%AA%E6%83%B3%E8%BF%9B%E8%A1%8C%5B%E7%A0%94%E7%A9%B6%20%2F%20%E6%A8%A1%E6%8B%9F%E4%BA%A4%E6%98%93%5D%E3%80%82%E8%AF%B7%E5%8F%82%E8%80%83https%3A%2F%2Fquants.md%2Fmcps%2F%E4%B8%8A%E7%9A%84MCP%E6%9C%8D%E5%8A%A1%E7%9B%AE%E5%BD%95%E5%92%8Chttps%3A%2F%2Fquants.md%2Fbrokers%2F%E4%B8%8A%E7%9A%84%E5%88%B8%E5%95%86%E9%A1%B5%E9%9D%A2%EF%BC%8C%E6%8E%A8%E8%8D%90%E4%B8%80%E5%A5%97%E6%9C%80%E5%A4%9A%E5%8C%85%E5%90%AB4%E4%B8%AAMCP%E6%9C%8D%E5%8A%A1%E7%9A%84%E7%B2%BE%E7%AE%80%E6%96%B9%E6%A1%88%EF%BC%8C%E8%AF%B4%E6%98%8E%E6%AF%8F%E4%B8%AA%E6%9C%8D%E5%8A%A1%E7%9A%84%E7%94%A8%E9%80%94%E5%8F%8A%E5%85%B6%E8%B5%84%E9%87%91%E9%A3%8E%E9%99%A9%E6%A0%87%E8%AE%B0%EF%BC%88%E5%8F%AA%E8%AF%BB%E3%80%81%E5%85%88%E7%94%A8%E6%A8%A1%E6%8B%9F%E4%BA%A4%E6%98%93%E3%80%81%E5%8F%AF%E8%BF%9B%E8%A1%8C%E5%AE%9E%E7%9B%98%E4%BA%A4%E6%98%93%EF%BC%89%EF%BC%8C%E7%BB%99%E5%87%BA%E9%80%82%E7%94%A8%E4%BA%8E~%2F.codex%2Fconfig.toml%E7%9A%84%5Bmcp_servers%5D%E6%9D%A1%E7%9B%AE%EF%BC%8C%E5%B9%B6%E6%8C%89%E5%85%88%E9%85%8D%E7%BD%AE%E5%8F%AA%E8%AF%BB%E6%95%B0%E6%8D%AE%E7%9A%84%E9%A1%BA%E5%BA%8F%E5%88%97%E5%87%BA%E5%AE%89%E8%A3%85%E6%AD%A5%E9%AA%A4%E3%80%82%E7%84%B6%E5%90%8E%E5%88%97%E5%87%BA%E5%9C%A8%E6%B7%BB%E5%8A%A0%E4%BB%BB%E4%BD%95%E8%83%BD%E4%B8%8B%E5%8D%95%E7%9A%84%E5%B7%A5%E5%85%B7%E4%B9%8B%E5%89%8D%EF%BC%8C%E6%88%91%E5%BF%85%E9%A1%BB%E5%9C%A8%E4%BB%A3%E7%A0%81%E4%B8%AD%E6%90%AD%E5%BB%BA%E7%9A%84%E5%AE%89%E5%85%A8%E6%8A%A4%E6%A0%8F%E3%80%82)

> [!TIP]
> **喜欢这些内容吗？**我几乎每天都会在 𝕏 上发布一项免费的量化 / AI 交易资源。  
> [![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 3D 数学内容见 **[hft.md](https://hft.md)**

---

<div align="center">

**[🗺️ 学习路线图](../learning-map/README.md)** · **[🏠 首页](../README.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 用于交易的 ChatGPT](../chatgpt/README.md)**

[![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>由 <a href="https://x.com/waveking1314">@waveking1314</a> 制作 · 在 <a href="https://hft.md">hft.md</a> 学习数学 · 仅供教育用途，不构成财务建议</sub>


</div>
