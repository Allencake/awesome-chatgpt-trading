<sub>[用于交易的 ChatGPT](README.md)</sub>

<a id="-getting-started-with-chatgpt-and-codex-for-trading"></a>
# 🚀 使用 ChatGPT 和 Codex 开始交易研究

<a id="chatgpt-vs-codex"></a>
## ChatGPT 与 Codex

| | **ChatGPT**（chatgpt.com、桌面端、移动端） | **Codex**（CLI、IDE 扩展、ChatGPT 桌面应用） |
|---|---|---|
| 最适合 | 学习、讲解、规划、快速分析 | 在项目中构建和运行代码 |
| 读取文件 | 你附加的文件 | 你的整个代码仓库 |
| 运行代码 | 在其分析专用沙盒中运行 | 在你的机器上、Codex 沙盒内运行，并需经你批准 |
| 连接工具 | ChatGPT 中的应用和连接器 | MCP 服务器、技能、自定义代理（[详情](mcp-skills-agents.md)） |
| 在本仓库中的用法 | **询问 ChatGPT** 按钮 | `codex "..."` 命令 + 六个技能 `$learn` `$explain` `$backtest` `$quiz` `$critique` `$desk` |

<a id="step-1-learn-with-chatgpt-2-minutes"></a>
## 第 1 步：用 ChatGPT 学习（2 分钟）

点击本仓库中的任意 **询问 ChatGPT** 按钮。它会打开一个已填好提示词的新聊天。在模型选择器中选择 **GPT-6.3 Astra**，阅读提示词，根据你的情况修改，然后发送。

[![询问 ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E4%BD%A0%E6%98%AF%E6%88%91%E7%9A%84%E9%87%8F%E5%8C%96%E4%BA%A4%E6%98%93%E5%AF%BC%E5%B8%88%E3%80%82%E5%9C%A8%E8%AE%B2%E8%A7%A3%E4%BB%BB%E4%BD%95%E5%86%85%E5%AE%B9%E4%B9%8B%E5%89%8D%EF%BC%8C%E5%85%88%E9%80%90%E4%B8%AA%E9%97%AE%E6%88%913%E4%B8%AA%E5%85%B3%E4%BA%8E%E6%88%91%E8%83%8C%E6%99%AF%E7%9A%84%E9%97%AE%E9%A2%98%E3%80%82%E7%84%B6%E5%90%8E%E7%94%A8%E6%88%91%E6%9C%80%E5%85%B3%E6%B3%A8%E7%9A%84%E5%B8%82%E5%9C%BA%E4%B8%BE%E4%BE%8B%EF%BC%8C%E8%A7%A3%E9%87%8A%E4%BB%80%E4%B9%88%E6%98%AF%E7%B3%BB%E7%BB%9F%E5%8C%96%E4%BA%A4%E6%98%93%EF%BC%8C%E5%B9%B6%E4%BB%A5%E4%B8%80%E4%B8%AA5%E9%A2%98%E6%B5%8B%E9%AA%8C%E7%BB%93%E6%9D%9F%E3%80%82)

<a id="step-2-install-codex"></a>
## 第 2 步：安装 Codex

使用 ChatGPT 桌面应用中的 Codex 应用，或通过[官方 Codex 仓库](https://github.com/openai/codex)中的任一命令安装 Codex CLI：

```bash
npm install -g @openai/codex      # 需要 Node.js
# 或者，在 macOS 上
brew install --cask codex
```

然后运行 `codex` 并选择 **使用 ChatGPT 登录**（Plus、Pro、Business、Edu 和 Enterprise 方案均可使用）。安装步骤会随时间变化；如果某条命令失败，请参阅官方 [Codex 文档](https://developers.openai.com/codex)。

<a id="step-3-open-this-repo"></a>
## 第 3 步：打开本仓库

```bash
git clone https://github.com/Allencake/awesome-chatgpt-trading
cd awesome-chatgpt-trading
pip install -r code/requirements.txt
codex
```

Codex 会在开始工作前自动读取 [AGENTS.md](../AGENTS.md)（[了解 AGENTS.md 的工作方式](https://learn.chatgpt.com/docs/agent-configuration/agents-md)）。该文件会要求它扮演你的导师，并遵循诚实回测规则。选择 **GPT-6.3 Astra** 作为模型，然后输入 `$learn`（或者运行 `/skills` 并选择 **learn**）。

也可以从现成提示词开始：

**▶ 在 Codex 中运行**（在仓库目录中，完成 `git clone` 后）：

```bash
codex "阅读 AGENTS.md、README.md 和 learning-map/README.md。扮演我的导师并遵循 learn 技能：一次问我一个问题来了解我的水平，然后和我一起开始第 1 阶段。"
```

<a id="persistent-mode-for-long-backtests"></a>
## 长时间回测的持续模式

有些任务要花好几个小时：大规模参数扫描、跨越 20 年的滚动前推，或完整的“想法 → 回测 → 评议”循环。这类任务可以使用**持续模式**（测试版）：

1. 在 ChatGPT 桌面应用中的 Codex 里，选择 **GPT-6.3 Astra**。
2. 按推理滑块旁边的 **∞**（无穷）按钮。
3. 给它一个明确且有完成标准的任务，例如：“对 `code/strategies/` 中的每个策略运行滚动前推，将每个结果表保存到 `results/`，然后按留出集 Sharpe 排名并撰写摘要。”

模型会持续处理这项任务，最长可达 24 小时，并检查进度、尝试不同方法。持续模式可能会使用大量额外 token，因此任务要具体。来源：[Codex 文档中的 GPT-6.3 Astra](https://learn.chatgpt.com/docs/whats-new/gpt-63-astra)。

> [!WARNING]
> 切勿在可以下实盘订单的项目中运行持续模式。长时间无人值守的任务应放在研究和仅限模拟交易的目录中。参见[防护措施](guardrails.md)。

<a id="step-4-start-your-own-research-project"></a>
## 第 4 步：开始自己的研究项目

1. 为你的策略研究新建一个文件夹。
2. 将 **[AGENTS.md 模板](templates/AGENTS.md)** 复制到该文件夹根目录，并命名为 `AGENTS.md`。它会设定 Codex 要遵循的研究规则（禁止前视偏差、计入成本、留出集、仅限模拟交易）。
3. 复制 `code/qtlib.py`，或者让 Codex 为你构建自己的引擎。
4. 在连接任何经纪商之前，先添加防护措施：[防护措施](guardrails.md)。
5. 添加数据工具：[MCP 服务器、技能与代理](mcp-skills-agents.md)。

<a id="step-5-use-the-workflows"></a>
## 第 5 步：使用工作流

按照[研究工作流](workflows.md)进行：想法 → 规格 → 回测 → 滚动前推 → 怀疑者评审 → 模拟交易。

<a id="tips-that-make-a-big-difference"></a>
## 让效果大不相同的建议

- **先要求它给出计划。**“开始写代码前，先写出计划并等我确认。”
- **让它自行运行验证。**说“运行脚本并给我看输出”，而不是“写一个脚本”。
- **让它提出反对意见。**“这个策略不起作用的最有力理由是什么？”
- **保留规格文件。**规则写在文件里、方便 Codex 重新读取时，它的表现会更好。
- **绝不粘贴密钥。**使用环境变量或 `.env` 文件（并将 `.env` 放入 `.gitignore`）。更多信息见[防护措施](guardrails.md)。

> [!TIP]
> **喜欢这些内容吗？**我几乎每天都会在 𝕏 上发布新的免费量化 / AI 交易资源。  
> [![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 在 **[hft.md](https://hft.md)** 学习 3D 数学

---

<div align="center">

**[🗺️ 学习路线图](../learning-map/README.md)** · **[🏠 首页](../README.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 用于交易的 ChatGPT](../chatgpt/README.md)**

[![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>由 <a href="https://x.com/waveking1314">@waveking1314</a> 制作 · 在 <a href="https://hft.md">hft.md</a> 学习数学 · 仅供教育用途，不构成财务建议</sub>


</div>
