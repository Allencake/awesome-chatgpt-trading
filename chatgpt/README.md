<a id="-chatgpt-for-trading"></a>
# 🤖 面向交易的 ChatGPT

如何安全地将 **ChatGPT**（聊天）和 **Codex**（智能编程代理）与 **GPT-6.3 Astra** 配合使用，让它担任你的**导师**、**研究助理**、**量化开发者**和**审慎的风险经理**。

| 页面 | 内容 |
|---|---|
| [🚀 入门](getting-started.md) | ChatGPT 与 Codex 的区别、安装、首次会话、持久模式、项目设置 |
| [💬 100 条可直接复制的提示词](prompts.md) | 学习、研究、编程、回测、风险管理、交易日志，一键使用 |
| [🔁 研究工作流](workflows.md) | 想法 → 规格 → 回测 → 滚动前推 → 审慎评审 → 模拟盘 → 实盘 |
| [🧩 MCP 服务器、技能与代理](mcp-skills-agents.md) | 数据和券商 MCP 服务器、本仓库的 Codex 技能、审慎评审自定义代理 |
| [🛡️ 安全护栏](guardrails.md) | 除非*你*另行指示，否则让代理始终停留在模拟盘 |
| [📄 AGENTS.md 模板](templates/AGENTS.md) | 可直接用于你自己的交易研究仓库的项目指令 |
| [运行交易台](run-the-desk.md) | 在 Codex 中运行 openai-tradingagents 交易台，或在 ChatGPT 聊天中查看其报告 |

<a id="what-to-use-when"></a>
## 该在什么时候用什么

| 工具 | 用途 | 使用方式 |
|---|---|---|
| **ChatGPT**（网页、桌面端、移动端） | 学习、讲解、测验、规划、阅读论文、研究讨论 | 点击本仓库中的任意 **Ask ChatGPT** 按钮，并在模型选择器中选择 **GPT-6.3 Astra** |
| **Codex**（CLI、IDE 扩展、ChatGPT 桌面应用） | 编写和运行代码、回测、审查、代理，以及任何会操作你文件的任务 | 克隆本仓库，在该目录中运行 `codex`；[AGENTS.md](../AGENTS.md) 会自动加载 |
| **Codex + 持久模式** | 长时间运行的任务：大型参数扫描、滚动前推、完整研究循环 | GPT-6.3 Astra + ∞ 按钮（[使用方法](getting-started.md#persistent-mode-for-long-backtests)） |

<a id="what-it-is-great-at-and-what-it-isnt"></a>
## 它擅长什么（以及不擅长什么）

| ✅ 擅长 | ⚠️ 注意 | ❌ 不要 |
|---|---|---|
| 按你的水平讲解概念、出题考你 | 它凭记忆给出的数字：用代码或数据核实 | 不设安全护栏就让它下实盘订单 |
| 将论文和想法转化为明确规则 | 市场“预测”：它没有水晶球 | 未经审查就把它的回测结果当成事实 |
| 编写、调试和审查回测代码 | 近期事件：使用网络搜索或数据工具 | 在聊天中粘贴 API 密钥 |
| 作为唱反调的审稿人评估你的结果 | 过度自信的策略判断：让它论证相反观点 | 仅仅因为代码“看起来没问题”就跳过模拟交易 |
| 构建仪表盘、交易日志和报告 | | |

<a id="this-repo-is-codex-ready"></a>
## 本仓库已适配 Codex

- **每个页面**都有 **Ask ChatGPT** 按钮，点击后会打开 chatgpt.com 并载入现成的提示词；许多页面还提供可在仓库目录中运行的 `codex "..."` 命令。
- **在 Codex 中打开本仓库**即可使用六项技能（位于 `.agents/skills/`），其中包括负责运行交易台的 `$desk`。在 Codex CLI 或 IDE 扩展中，输入 `$` 来提及技能，或运行 `/skills` 选择技能。Codex 也会在你的请求符合某项技能时自行选择它。

| 技能 | 功能 |
|---|---|
| `$learn` | 个性化导师：评估你的水平，并带你沿学习路线逐步学习 |
| `$explain <strategy>` | 简明讲解任意策略页面，提供一个数字示例和测验 |
| `$backtest <idea>` | 将想法转成规格，并使用 `code/qtlib.py` 进行诚实的回测 |
| `$quiz <topic>` | 面试式测验，逐题考查任意主题 |
| `$critique <file>` | 对回测或策略进行严格的量化审查 |
| `$desk <ticker>` | 针对某个标的运行交易台，解释其 GO、GO SMALLER 或 NO-GO 结论；默认使用模拟盘（[使用方法](run-the-desk.md)） |

**▶ 在 Codex 中运行**（克隆仓库后，在仓库目录中执行）：

```bash
codex "阅读 AGENTS.md 和 chatgpt/README.md，然后用 learn 技能带我学习。先一次问一个问题，了解我目前在数学、编程和市场方面的水平。"
```

关于技能、MCP 服务器和自定义代理的更多信息：[MCP 服务器、技能与代理](mcp-skills-agents.md)。

<a id="go-further"></a>
## 深入了解

- hft.md 收录的 **[1,569 条 AI 交易提示词](https://hft.md/prompts/)**，标注了许可和资金风险
- quants.md 上的 **[交易者 MCP 服务器](https://quants.md/mcps/)** 和 **[券商连接器](https://quants.md/brokers/)**，均标注为只读 / 模拟盘优先 / 可进行实盘交易（MCP 服务器可在 Codex 中使用）
- 在 **[hft.md](https://hft.md)** 上通过 3D 可视化学习每种策略背后的数学原理

> [!TIP]
> **觉得有帮助吗？** 我几乎每天都会在 𝕏 上发布一项新的免费量化 / AI 交易资源。  
> [![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 在 **[hft.md](https://hft.md)** 上学习 3D 数学

---

<div align="center">

**[🗺️ 学习路线图](../learning-map/README.md)** · **[🏠 首页](../README.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 面向交易的 ChatGPT](../chatgpt/README.md)**

[![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>由 <a href="https://x.com/waveking1314">@waveking1314</a> 制作 · 在 <a href="https://hft.md">hft.md</a> 学习数学 · 仅供教育用途，不构成金融建议</sub>


</div>
