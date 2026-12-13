<sub>[用于交易的 ChatGPT](README.md)</sub>

<a id="run-the-desk-from-chatgpt-or-codex"></a>
# 在 ChatGPT 或 Codex 中运行交易台

[交易台](../desk/)名为 **openai-tradingagents**：只需一条命令，就能让 GPT-6.3 Astra 制定交易计划，由成本更低的模型和开源交易工具开展研究，再由 Astra 给出 GO / GO SMALLER / NO-GO 结论，并用 Python 规则核对每个数字。运行环境决定了它能做什么。

| 运行环境 | 可用功能 | 能下单吗？ |
|---|---|---|
| Codex（ChatGPT 桌面应用、CLI 或网页端） | 安装并运行交易台、读取报告、解释结论 | 默认使用模拟交易，且只有在你要求下单时才会下单。实盘下单只能通过交易台受控的 `--live --send` 执行，而且必须由你输入这条明确指令 |
| ChatGPT 对话 | 仅供研究：评议你粘贴的报告 | 不能 |

<a id="codex-the-full-desk"></a>
## Codex：完整交易台

1. 在 Codex 中打开此仓库（ChatGPT 桌面应用的 Codex 标签页、终端中的 `codex`，或连接了该仓库的 Codex 网页版）。
2. 输入：**Run the desk on AAPL**。你也可以输入 `$desk AAPL`，直接调用[交易台技能](../.agents/skills/desk/SKILL.md)。
3. Codex 会遵循 [AGENTS.md](../AGENTS.md)：必要时运行安装程序，检查 `openai-tradingagents doctor`，运行交易台，并汇总 `desk/reports/` 中最新报告的结论表。
4. 如需另一种意见，输入：**让 risk-judge 代理审查最新的交易台报告。** [risk-judge](../.codex/agents/risk-judge.toml) 是一个自定义代理，唯一任务就是反驳这笔交易。

运行所需条件：

- 在 `desk/.env` 中设置 `OPENAI_API_KEY`（由你自行添加），以使用 GPT-6.3 Astra；或者通过 `codex login` 登录 ChatGPT（并为 Vibe-Trading 运行一次 `openai-tradingagents vibe-login`），交易台将使用你的套餐允许的模型。两者都没有时，Codex 会运行 `--dry-run`，展示所有命令，但不会发起任何调用。
- Python 3.11 至 3.13。

Codex 在此遵守以下规则：

- 除非你在当前会话中明确输入了相应指令，否则绝不会运行 `--paper --send`、`--live` 或 `--send`。GO 结论不等于授权。
- 绝不打印你的密钥，也不会替你修改 `desk/.env` 中的值。
- 实盘资金默认关闭，需要由你亲自设置多个独立选项才能启用。先使用模拟交易。连接任何券商前，请阅读[安全护栏](guardrails.md)。

**可选：在 Codex 中使用 Alpaca。** [.codex/config.toml](../.codex/config.toml) 包含 Alpaca 官方 MCP 服务器（[alpacahq/alpaca-mcp-server](https://github.com/alpacahq/alpaca-mcp-server)），默认关闭并设为模拟交易。要使用它，请先安装 uv，在 shell 中导出 Alpaca 模拟交易密钥 `ALPACA_API_KEY` 和 `ALPACA_SECRET_KEY`（切勿写入文件），将 `enabled = true`，然后在 Codex 中运行 `/mcp`。`ALPACA_PAPER_TRADE = "false"` 表示使用真实资金，请保持为 `"true"`。有关 MCP 服务器、技能和代理的更多信息，请见 [mcp-skills-agents.md](mcp-skills-agents.md)。

<a id="chatgpt-chat-research-only"></a>
## ChatGPT 对话：仅供研究

普通的 ChatGPT 对话无法运行交易台，也不能下单，但可以作为不错的第二位审阅者：

1. 在 Codex 或终端中运行交易台，然后打开 `desk/reports/` 中的报告。
2. 将整份报告粘贴到与 GPT-6.3 Astra 的对话中，并提出以下要求：

```text
这是一份交易台报告。请以审慎的风险经理身份进行评估。
检查入场价、止损价和目标价是否符合价格指标，仓位规模是否匹配资金规模，系统之间有哪些分歧，以及哪些即将发生的事件可能推翻交易逻辑。
请给出同意 / 缩小仓位 / 否决的意见，列出反对这笔交易的 5 个最有力理由，并说明哪些证据会改变你的判断。不要编造价格；缺少数据时请明确指出。
```

3. 将答复视为又一个参考意见。ChatGPT 看不到实时价格，除非它进行搜索，所以请核实它给出的任何数字。

> [!WARNING]
> 仅供研究和模拟交易，不构成财务建议。任何模型、规则集或结论都无法保证结果。

> [!TIP]
> **喜欢这个项目吗？** 我几乎每天都会在 X 上发布新的免费量化 / AI 交易资源。  
> [![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 在 **[hft.md](https://hft.md)** 上用 3D 探索数学

---

<div align="center">

**[学习路线图](../learning-map/README.md)** · **[首页](../README.md)** · **[策略](../strategies/README.md)** · **[用于交易的 ChatGPT](../chatgpt/README.md)**

[![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>由 <a href="https://x.com/waveking1314">@waveking1314</a> 制作 · 在 <a href="https://hft.md">hft.md</a> 学习数学 · 仅供教育用途，不构成财务建议</sub>

</div>
