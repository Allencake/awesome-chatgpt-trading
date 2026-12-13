---
name: desk
description: 在给定股票代码上运行 openai-tradingagents desk，并解释其 GO / GO SMALLER / NO-GO 判定。适用于用户要求运行 desk、分析或研究某个股票代码（例如“在 AAPL 上运行 desk”），或询问最新 desk 报告内容时。
---

Ticker：此 skill 所对应的用户给出的代码（例如 `$desk AAPL`）。如果用户没有提供，请询问一个代码。

desk 位于 `desk/`（如果存在，请查看 `desk/README.md`）。仅用于研究和模拟交易，不构成投资建议。

1. `cd desk`。如果缺少 `.venv`，运行安装程序：macOS / Linux 上运行 `sh install.sh`，Windows 上运行 `powershell -ExecutionPolicy Bypass -File .\install.ps1`。告诉我这可能需要几分钟。
2. 运行 `.venv/bin/openai-tradingagents doctor`（Windows：`.venv\Scripts\openai-tradingagents.exe doctor`）。告诉我安装了哪些工具，以及是否可以使用 OpenAI 密钥或 Codex 登录。对于每个密钥，只能说“已设置”或“缺失”，绝不可透露密钥值。
3. 如果 doctor 显示存在 `OPENAI_API_KEY` 或可用的 `codex` 登录，则运行 `.venv/bin/openai-tradingagents <SYMBOL>`（Windows：`.venv\Scripts\openai-tradingagents.exe <SYMBOL>`）。如果两者都不可用，则运行 `.venv/bin/openai-tradingagents <SYMBOL> --dry-run`（Windows：`.venv\Scripts\openai-tradingagents.exe <SYMBOL> --dry-run`），说明没有调用任何服务，并告诉我如何自行添加密钥（写入 `desk/.env`，由我编辑，不要替我编辑），或如何使用 `codex login` 登录，然后运行 `.venv/bin/openai-tradingagents vibe-login`（Windows：`.venv\Scripts\openai-tradingagents.exe vibe-login`）。这两个命令都会打开浏览器，因此应由我亲自运行。
4. 打开最新的 `desk/reports/<TICKER>-*.md` 报告（不要打开 `-datapack` 文件）并按下文说明向我解读。

如何解读报告：
- **最终判定**才是最终依据。它综合了裁判的判断和 Python 检查结果；Python 只能让判定更严格，不能放宽。
- **硬性规则**和**交易法则**由 Python 检查。任何一项 FAIL 都意味着 NO-GO；SIZE CUT 表示仓位已缩小。列出每一项 FAIL 和 SIZE CUT 及其原因。
- **裁判**：模型给出的判定、方向、入场价、止损价、目标 1 和目标 2，以及判断理由。然后务必说明**系统分歧之处**。
- **Python 计算结果**：仓位大小、美元风险和风险回报比。检查这些数值是否与所用资金相符（默认值为 10,000）。
- **目标仓位**是 `--paper` 将会构建的确切订单。“none”表示不交易。
- **成本**：本次运行消耗的 token 数量和美元金额。

用简短表格总结（最终判定、方向、入场价、止损价、目标 1、目标 2、仓位、美元风险、规则、法则），然后用通俗语言列出最重要的 3 个看多理由和 3 个看空理由。提供 `risk-judge` agent（`.codex/agents/risk-judge.toml`），以便从反对该交易的角度进行第二意见评估。

先模拟交易：
- 除非我在本次会话中明确输入了完全相同的请求，否则绝不运行 `--paper --send`、`--live` 或 `--send`。GO 判定不等于获准交易。
- 实盘（`--live`）还需要由我亲自设置的配置。绝不替我编辑 `desk/.env` 中的值，绝不启用实盘交易，也绝不移除或削弱任何安全检查。
- 绝不打印、记录或提交 API 密钥或机密信息。
- 建议先进行至少数周的模拟交易，并使用 `openai-tradingagents score` 检查成绩，然后再考虑实盘交易。
