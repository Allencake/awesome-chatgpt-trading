<sub>[ChatGPT 量化交易指南](README.md)</sub>

<a id="-guardrails-keep-codex-on-paper-until-you-say-otherwise"></a>
# 🛡️ 安全护栏：未经你明确同意，Codex 只在模拟环境中运行

连接到券商的 AI 智能体能力很强，也可能很快造成高昂损失。在连接任何可以下单的工具**之前**，先设置好安全护栏。

<a id="the-principles"></a>
## 基本原则

1. **先只读。** 从只读数据的 MCP 服务器开始，之后再添加交易工具。
2. **默认模拟交易。** 只有经过慎重、明确的切换，才允许实盘交易。
3. **把硬性限制写进代码，而不是提示词。** 提示词可能被忽略或误解；订单代码中的检查则可以直接拒绝订单。
4. **每次调用券商前都先询问。** 至少在你信任这套配置之前如此。把这一要求写进 [AGENTS.md](templates/AGENTS.md)，并保持 Codex 的审批功能开启。
5. **记录所有操作。** Codex 发送的每笔订单和券商的每条回复，都以只追加的方式记录。
6. **代码和聊天中都不要放密钥。** 使用环境变量。
7. **使用独立账户。** 如果要实盘交易，请使用专用子账户，账户余额保持较低，并确保 API 密钥没有提现权限。

<a id="guardrails-to-build-into-your-code"></a>
## 在代码中加入安全护栏

让所有订单都经过同一个函数（例如 `place_order()`），并在违反规则时拒绝订单。请 Codex 编写这些检查及其测试，然后亲自阅读代码。

| 安全护栏 | 作用 |
|---|---|
| **仅模拟交易开关** | 默认使用模拟交易端点。只有环境变量（例如 `TRADING_LIVE=1`）已设置，*并且*你在终端中确认后，才使用实盘端点。 |
| **最大订单规模** | 拒绝任何名义金额超过你设定上限的单笔订单 |
| **交易时段检查** | 你的交易所常规交易时段以外不允许下单 |
| **每日亏损熔断开关** | 当日亏损超过限额后，撤销未成交订单、阻止新订单，并要求手动重置 |
| **仅交易权限的 API 密钥** | 创建仅有交易权限的密钥：不允许提现；如果券商支持，则设置 IP 白名单 |
| **从环境变量读取密钥** | 代码从环境变量或列在 `.gitignore` 中的 `.env` 文件读取密钥；绝不硬编码，也绝不粘贴到聊天中 |
| **审计日志** | 将每笔订单、券商回复和拒绝记录追加到日志文件中 |
| **前视偏差检查** | 测试在 bar *t* 上生成的信号只使用截至 *t* 的数据，并在 bar *t+1* 执行交易 |
| **交易前检查清单** | 在任何策略投入实盘前，最终确认策略规格、规模、止损、每日亏损限额，以及模拟交易或实盘模式 |

实盘前进行最终审查时，请运行 [skeptic 自定义智能体](mcp-skills-agents.md#-custom-agents-subagents)，或对订单代码使用 `$critique` 技能。

<a id="codex-settings-that-help"></a>
## 有助于安全操作的 Codex 设置

- **沙盒与审批。** Codex 会在沙盒中运行命令；尝试在沙盒之外操作时会请求你的批准。让 Codex 保持在沙盒中（仅做研究时使用 `workspace-write` 或 `read-only`），并开启按需审批；对于存放券商密钥的项目，绝不要使用完全访问权限（`danger-full-access`）。请参阅 [Codex 文档：沙盒](https://developers.openai.com/codex/concepts/sandboxing)。
- **在 AGENTS.md 中设置项目规则。** 将 [AGENTS.md 模板](templates/AGENTS.md)中的安全规则放在项目根目录。Codex 开始工作前会先读取 AGENTS.md。
- **用 Hooks 增加一层保护。** Codex 可以在调用工具前运行 hook（例如，在未设置 `TRADING_LIVE` 时阻止券商工具调用）。运行前必须审查并信任 hook；格式请参阅 [Codex Hooks 文档](https://learn.chatgpt.com/docs/hooks)。把 hook 当作第二道锁，绝不要将它作为唯一防线：熔断开关仍应保留在订单代码中。
- **长时间运行任务中不要使用实盘密钥。** 仅在研究项目或仅限模拟交易的项目中运行[持久模式](getting-started.md#persistent-mode-for-long-backtests)。

<a id="know-what-a-tool-can-do-with-your-money"></a>
## 了解工具能如何动用你的资金

quants.md 为每个 [MCP 服务器](https://quants.md/mcps/)和[券商连接器](https://quants.md/brokers/)标注了**只读**、**先模拟**或**可实盘交易**。安装任何工具前先检查标签，并阅读其源代码。

[![向 ChatGPT 提问](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E6%88%91%E5%87%86%E5%A4%87%E9%80%9A%E8%BF%87%20MCP%20%E6%9C%8D%E5%8A%A1%E5%99%A8%E5%B0%86%20Codex%20%E8%BF%9E%E6%8E%A5%E5%88%B0%E4%B8%80%E5%AE%B6%E5%88%B8%E5%95%86%E3%80%82%E8%AF%B7%E7%BB%99%E6%88%91%E4%B8%80%E4%BB%BD%E5%AE%89%E5%85%A8%E6%A3%80%E6%9F%A5%E6%B8%85%E5%8D%95%EF%BC%8C%E6%B6%B5%E7%9B%96%EF%BC%9AAPI%20%E5%AF%86%E9%92%A5%E6%9D%83%E9%99%90%E8%8C%83%E5%9B%B4%E3%80%81%E6%8F%90%E7%8E%B0%E6%9D%83%E9%99%90%E3%80%81IP%20%E7%99%BD%E5%90%8D%E5%8D%95%E3%80%81%E5%AD%90%E8%B4%A6%E6%88%B7%E3%80%81%E6%A8%A1%E6%8B%9F%E4%BA%A4%E6%98%93%E4%B8%8E%E5%AE%9E%E7%9B%98%E7%AB%AF%E7%82%B9%E3%80%81%E4%BB%A3%E7%A0%81%E4%B8%AD%E7%94%A8%E4%BA%8E%E9%98%BB%E6%AD%A2%E8%AE%A2%E5%8D%95%E7%9A%84%E6%A3%80%E6%9F%A5%EF%BC%88%E4%BB%85%E6%A8%A1%E6%8B%9F%E4%BA%A4%E6%98%93%E5%BC%80%E5%85%B3%E3%80%81%E6%9C%80%E5%A4%A7%E8%AE%A2%E5%8D%95%E8%A7%84%E6%A8%A1%E3%80%81%E6%AF%8F%E6%97%A5%E4%BA%8F%E6%8D%9F%E7%86%94%E6%96%AD%E5%BC%80%E5%85%B3%EF%BC%89%E3%80%81Codex%20%E6%B2%99%E7%9B%92%E5%92%8C%E5%AE%A1%E6%89%B9%E8%AE%BE%E7%BD%AE%E3%80%81%E6%97%A5%E5%BF%97%E8%AE%B0%E5%BD%95%EF%BC%8C%E4%BB%A5%E5%8F%8A%E5%90%AF%E7%94%A8%E5%AE%9E%E7%9B%98%E4%BA%A4%E6%98%93%E5%89%8D%E5%BA%94%E8%BF%9B%E8%A1%8C%E7%9A%84%E6%B5%8B%E8%AF%95%E3%80%82%E7%84%B6%E5%90%8E%E5%88%97%E5%87%BA%20AI%20%E6%99%BA%E8%83%BD%E4%BD%93%E6%9C%80%E5%8F%AF%E8%83%BD%E5%AF%BC%E8%87%B4%E6%88%91%E4%BA%8F%E9%92%B1%E7%9A%84%205%20%E7%A7%8D%E6%96%B9%E5%BC%8F%EF%BC%8C%E5%B9%B6%E5%88%86%E5%88%AB%E8%AF%B4%E6%98%8E%E5%AF%B9%E5%BA%94%E7%9A%84%E5%AE%89%E5%85%A8%E6%8A%A4%E6%A0%8F%E3%80%82)

> [!WARNING]
> 没有任何安全护栏是万无一失的。绝不要将存有你承受不起损失资金的账户连接到自主智能体。

> [!TIP]
> **喜欢这里的内容吗？** 我几乎每天都会在 𝕏 发布新的免费量化交易 / AI 交易资源。  
> [![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 3D 数学内容见 **[hft.md](https://hft.md)**

---

<div align="center">

**[🗺️ 学习路线图](../learning-map/README.md)** · **[🏠 首页](../README.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 ChatGPT 量化交易指南](../chatgpt/README.md)**

[![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>由 <a href="https://x.com/waveking1314">@waveking1314</a> 制作 · 在 <a href="https://hft.md">hft.md</a> 学习数学 · 仅供教育用途，不构成投资建议</sub>


</div>
