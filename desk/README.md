<a id="openai-tradingagents"></a>
# OpenAI TradingAgents

[English](README.en.md)

**以 GPT-6.3 Astra 为核心，运行一支交易智能体对冲基金团队。**

与 OpenAI、Tauric、HKUDS、virattt 或 Alpaca 均无关联。默认用于研究和模拟交易；不承诺收益。

```
git clone https://github.com/Allencake/awesome-chatgpt-trading.git && cd awesome-chatgpt-trading/desk && ./install.sh
```

基于 HKUDS/Vibe-Trading、TauricResearch/TradingAgents 和 openai/openai-agents-python 构建。命令行工具名为 `openai-tradingagents`。它移植自我们自己的 [Gemini-TradingAgents](https://github.com/51bodila/Gemini-TradingAgents)。在 Windows 上，请运行 `powershell -ExecutionPolicy Bypass -File .\install.ps1`，而不是 `./install.sh`。之后从对应环境运行工具：macOS 和 Linux 使用 `.venv/bin/openai-tradingagents`，Windows 使用 `.venv\Scripts\openai-tradingagents.exe`。以下示例为简洁起见均写作 `openai-tradingagents`。

它做什么，概括为四步：

1. GPT-6.3 Astra（核心）编写交易思路：包括论点、失效条件和测试计划。
2. Vibe-Trading 获取价格、基本面和新闻，并回测该计划，同时进行 walk-forward 检验。
3. 委员会展开辩论：多头对空头，另有风险主管和投资组合经理参与。
4. Astra 裁判审阅全部内容，给出 GO、GO SMALLER 或 NO-GO，并提供入场价、止损价、目标位 1、目标位 2 和仓位。

裁判完成后，程序会用纯 Python 执行硬性风控规则和 19 条借鉴 Jane Street 公开资料的规则。它们只能否决交易或缩小仓位，不能放宽限制。

**要求：Python 3.11、3.12 或 3.13；以及 OpenAI API key 或带 Codex CLI 的 ChatGPT 套餐。**支持 Windows、macOS、Linux。获取市场数据不需要额外密钥。Yahoo Finance 有时会限流或拦截请求；如果价格数据获取失败，等待几分钟后重试。在启用了 HTTPS 检查的 Windows 杀毒软件环境中，若出现 `CERTIFICATE_VERIFY_FAILED` 错误，说明 Python 不信任该杀毒软件的证书：安装程序会在 `.tools\vibe` 中加入 `pip-system-certs`，使其使用 Windows 证书存储。

<a id="what-you-need"></a>
## 需要准备什么

| 路径 | 所需内容 | 会运行 GPT-6.3 Astra 吗？ |
|---|---|---|
| API | `OPENAI_API_KEY` | 是 |
| Codex | ChatGPT 登录（`codex login`），且 `codex` 在 PATH 中 | 否：改用 `gpt-6.2-sol`；报告会注明实际运行的模型 |
| ai-hedge-fund | `FINANCIAL_DATASETS_API_KEY` | 可选阶段 |
| 模拟订单 | Alpaca 模拟交易密钥（`ALPACA_KEY`、`ALPACA_SECRET`） | 不属于模型步骤 |
| 实盘订单 | 默认关闭，参见 [LIVE.md](LIVE.md) | 不属于模型步骤 |

```
openai-tradingagents AAPL

 1. strategist   核心          GPT-6.3 Astra，高推理强度：论点和测试计划（通过 TradingAgents，或直接完成）
 2. collector    Vibe-Trading  价格、基本面、新闻；对计划进行回测和 walk-forward 检验
 3. analyst      委员会        多头 vs 空头 vs 风险主管 vs 投资组合经理   （第 2、3 阶段同时运行）
 4. judge        Agents SDK    GPT-6.3 Astra，xhigh 推理强度：GO / GO SMALLER / NO-GO，并给出入场价、止损价、目标位 1、目标位 2
 5. Python       硬性规则      风控规则和 Jane Street 规则，只会收紧；计算仓位；可选 Alpaca PAPER 订单
```

<a id="demo"></a>
## 演示

`openai-tradingagents AAPL --dry-run --backend api` 的输出（dry run 不会调用模型，也不需要密钥；它会打印团队将要运行的所有命令）：

```text
Backend        dry-run
Strategist (TradingAgents not available) gpt-6.3-astra      dry-run  $ tradingagents -p <question> --model openai/gpt-6.3-astra --reasoning high --limit question.time=20m
Vibe-Trading   gpt-6.3-astra      dry-run  $ vibe-trading --no-rich -p "Data pack for AAPL ..." --max-iter 20
Investment committee (Vibe-Trading) gpt-6.3-astra      dry-run  $ vibe-trading --swarm-run investment_committee "{"target": "AAPL", "market": "US"}"
Judge          dry-run
Verdict: NO-GO
Report: reports/AAPL-20261211-2354-dryrun.md
TradingView: open Pine Editor, paste reports/AAPL_20261211-2354-dryrun.pine, click Add to chart
```

dry run 总是以 NO-GO 结束，因为没有询问任何模型。实际运行会在同一份报告中填入论点、回测结果、委员会意见和裁判给出的价位。

<a id="what-it-is-built-on"></a>
## 构建所依托的项目

| 用途 | 项目 | Stars（2026 年 12 月 12 日） | 许可证 | 模型角色 |
|---|---|---|---|---|
| 数据包、回测、walk-forward | [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 39,968 | MIT | collector |
| 投资委员会（`--swarm-run investment_committee`） | [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 39,968 | MIT | analyst |
| 为核心论点提供研究的智能体 | [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | 126,096 | Apache-2.0 | strategist |
| 最终裁判 | [openai/openai-agents-python](https://github.com/openai/openai-agents-python) | 31,159 | MIT | judge |
| 可选投资委员会（`--only aihf`） | [virattt/ai-hedge-fund](https://github.com/virattt/ai-hedge-fund) | 65,079 | MIT | analyst |
| Codex（MCP）发起的可选模拟订单 | [alpacahq/alpaca-mcp-server](https://github.com/alpacahq/alpaca-mcp-server) | 1,171 | MIT | 无 |

Stars 数据来自 GitHub API，统计截至 2026 年 12 月 12 日。openai-tradingagents 会将这些项目作为独立工具安装，并通过命令行调用；不会复制或导入它们的代码。TradingAgents 和 ai-hedge-fund 在各自文档中说明它们不会下单。TradingAgents CLI 采用交互式操作；若使用 Tauric 以外的提供方，它需要 Tauric API key（`TAURIC_API_KEY`）来获取文件和新闻。当 CLI 不可用时，团队会把同一个问题直接交给 strategist 模型，并在报告的阶段状态中注明。alpaca-mcp-server 默认使用模拟交易（`ALPACA_PAPER_TRADE=true`）。本团队采用 MIT 许可证。参见 [NOTICE.md](../NOTICE.md)。

<a id="which-model-does-which-job"></a>
## 各模型负责什么工作

| 角色 | 默认模型 | 推理强度 | 工作内容 |
|---|---|---|---|
| strategist（核心） | `gpt-6.3-astra` | high | 论点、失效条件、测试计划；分派工作 |
| judge | `gpt-6.3-astra` | xhigh | 通过 OpenAI Agents SDK 给出最终判定和价位 |
| analyst | `OTA_MODEL_FAST`（默认 `gpt-6.3-astra`） | low | 委员会分析和辩论 |
| collector | `OTA_MODEL_FAST`（默认 `gpt-6.3-astra`） | low | 将原始数据和文件整理成简短记录 |

GPT-6.3 Astra 的标价为每 100 万输入 token 8 美元、每 100 万输出 token 40 美元，上下文窗口为 1.05M token，最大输出为 128K（依赖这些数据前，请查看 openai.com/api/pricing）。可在 `.env` 中通过 `OTA_MODEL_<ROLE>` 和 `OTA_EFFORT_<ROLE>` 为任意角色更换模型或推理强度，例如 `OTA_MODEL_JUDGE` 或 `OTA_EFFORT_ANALYST`。运行 `openai-tradingagents models` 可查看当前设置。

<a id="install"></a>
## 安装

Python 3.11、3.12 或 3.13。

```
# macOS / Linux
./install.sh
.venv/bin/openai-tradingagents doctor

# Windows (PowerShell)
powershell -ExecutionPolicy Bypass -File .\install.ps1
.venv\Scripts\openai-tradingagents.exe doctor
```

安装程序的工作方式类似 pipx：每个工具都有独立环境，避免依赖冲突。`.venv` 存放 openai-tradingagents 和 OpenAI Agents SDK；`.tools/vibe` 存放 Vibe-Trading；只有使用 `--with-hedge-fund`（Windows：`-WithHedgeFund`）时，`.tools/aihf` 才会存放 ai-hedge-fund；TradingAgents 通过 npm 安装到 `.tools/ta`（需要 Node.js 20 或更新版本，且没有 Windows 构建版本；在 Windows 上以及其他缺少它的环境中，strategist 会直接回答同一问题，并在报告中注明）。openai-tradingagents 通过完整路径运行各工具。安装程序会将 `.env.example` 复制为 `.env`。

以下命令为简写。你可以先激活虚拟环境（`source .venv/bin/activate`；在 Windows PowerShell 中运行 `Set-ExecutionPolicy -Scope Process Bypass`，然后运行 `.venv\Scripts\Activate.ps1`），也可以将 `.venv/bin/`（Windows：`.venv\Scripts\`）加入 `openai-tradingagents` 前的路径。

检查安装情况：

```
openai-tradingagents doctor        # 检查安装了哪些工具、设置了哪些密钥（绝不打印密钥值）
openai-tradingagents models        # 查看各工作对应的模型
```

<a id="two-ways-to-run-it"></a>
## 两种运行方式

**A. 使用 OpenAI API key（GPT-6.3 Astra）。**在 `.env` 中填入一个密钥：

```
OPENAI_API_KEY=...        # platform.openai.com
```

团队会直接调用 OpenAI Responses API。费用按 token 计算，采用 OpenAI API 价格。

**B. 不使用 API key，通过 ChatGPT 套餐运行。**安装 Codex CLI 并登录一次：

```
codex login
openai-tradingagents vibe-login        # 登录 Vibe-Trading 自己的 ChatGPT 账号，一次即可（会打开浏览器）
openai-tradingagents AAPL --backend codex
```

若未设置 `OPENAI_API_KEY`，团队会通过你的 ChatGPT 登录，在 `codex exec` 中运行所有模型调用；用量计入套餐限额，而不是按 token 计费。需要注意一个限制：通过 ChatGPT 登录时，Codex 目前尚不提供 `gpt-6.3-astra`。如果 Codex 拒绝运行该模型，团队会回退到 `gpt-6.2-sol`（通过 `OTA_CODEX_FALLBACK` 更改），报告会注明每个角色实际运行的模型。若要让 Astra 担任核心和裁判，请使用方式 A。

`--backend auto`（默认值）会在设置了 `OPENAI_API_KEY` 时选择 API；否则若 `codex` 位于 PATH 中，则选择 Codex；若两者都不满足，则会停止并提示需要配置什么。使用 `--backend api` 或 `--backend codex` 可指定后端。

<a id="use"></a>
## 使用

```
openai-tradingagents AAPL                          # 运行所有阶段，在 reports/ 中生成一份 Markdown 报告
openai-tradingagents AAPL --dry-run                # 打印将要运行的所有命令，不实际调用，不需要密钥
openai-tradingagents AAPL --fast                   # 最省成本的模式：短时运行 Vibe-Trading，只调用一次委员会
openai-tradingagents AAPL --deep                   # 加强版 Vibe-Trading 运行：更慢、成本更高
openai-tradingagents AAPL --capital 10000          # 按此资金规模计算仓位
openai-tradingagents AAPL --only vibe,committee    # 选择运行阶段（核心、vibe、committee、aihf）；裁判始终运行
openai-tradingagents AAPL --backend codex          # 强制使用 ChatGPT 登录路径
openai-tradingagents score                         # 根据后续价格评估过去的调用
openai-tradingagents audit strategy.py --report r.md   # 核心模型列出策略中的问题，裁判逐条确认
```

每次运行都会保存数据包（`reports/<TICKER>-<time>-datapack.json` 和 `.md`）：包括带有数据截至日期的 Yahoo Finance Python 价格指标，以及附有来源的 Vibe-Trading 价格、基本面、新闻和回测结果。委员会、核心模型和裁判都以此为依据进行分析。

报告包含最终判定、硬性规则检查、裁判的理由、各系统之间发现的分歧、Python 计算出的仓位、含目标位 1 和目标位 2 的目标仓位、每个工具的命令和输出、各角色实际运行的模型与后端，以及包含 token 用量和费用的表格。

<a id="run-it-from-codex"></a>
## 通过 Codex 运行

在 Codex（ChatGPT 桌面应用或 `codex` CLI）中打开此仓库，然后输入：

```
在 AAPL 上运行交易团队
```

Codex 会读取 [AGENTS.md](../AGENTS.md) 和 [`$desk` 技能](../.agents/skills/desk/SKILL.md)，运行 `openai-tradingagents doctor`，随后运行交易团队，并带你查看报告。除非你提出要求，否则它绝不会下单；实盘订单仍须通过下方的所有关卡。

<a id="paper-trading"></a>
## 模拟交易

`--paper` 会将最新判定转换为 Alpaca bracket 订单：限价入场、止损、整数股；一半股票在目标位 1 止盈，其余在目标位 2 止盈（只有一股时，使用一个目标位为目标位 2 的 bracket）。默认只打印订单。`--send` 会使用 Alpaca 模拟账户中的 `ALPACA_KEY` 和 `ALPACA_SECRET`，将订单提交至 `https://paper-api.alpaca.markets`（无需入金）。dry run 结果和 NO-GO 判定会被拒绝。仅支持股票。

```
openai-tradingagents AAPL --paper           # 打印 PAPER 订单
openai-tradingagents AAPL --paper --send    # 将订单发送到 Alpaca PAPER
```

<a id="live-trading-off-by-default"></a>
## 实盘交易（默认关闭）

实盘交易默认关闭，只有主动启用后才能使用。先在模拟环境中运行，并在切换前阅读 [LIVE.md](LIVE.md)。

1. 必须同时带上两个标志：`openai-tradingagents AAPL --live --send`。不带 `--send` 时只会打印订单。
2. `.env` 中必须设置 `OTA_ENABLE_LIVE=yes`，并配置单独的实盘密钥 `ALPACA_LIVE_KEY` 和 `ALPACA_LIVE_SECRET`。
3. 必须在提示时输入代码和数量以确认；若没有终端输入，程序会拒绝操作。
4. 适用硬性上限：每笔订单最大名义金额 `OTA_LIVE_MAX_NOTIONAL`（默认 1000 USD）、每日亏损限额，以及用于阻止新订单的 `KILL` 文件。
5. 每笔实盘订单都会写入只追加的日志；仅允许使用 `paper-api.alpaca.markets` 和 `api.alpaca.markets` 作为端点。

<a id="cost"></a>
## 成本

方式 A 按上文各角色的价格收取 OpenAI API token 费用。我们尚未测量 API 完整报告的典型费用，因此这里不提供每份报告的估算。每份报告末尾都有用量表，列出各阶段的 token 数和费用，因此你可以看到每次运行的实际成本。先运行 `--dry-run`，然后运行 `--fast`；按计划定期运行前，请在 OpenAI 账户中设置用量限额。方式 B 使用 ChatGPT 套餐的限额，不按 token 计费。

<a id="hard-rules"></a>
## 硬性规则

裁判完成后，由纯 Python 执行检查。裁判可以更严格，但不能放宽；最终判定采用两者中更严格的一方。所有限额均在 `.env` 中设置（参见 `.env.example`）。

| 规则 | 默认值 |
|---|---|
| 每笔交易止损时的最大亏损 | 资金的 1% |
| 最大仓位 | 资金的 20% |
| 最低收益风险比 | 1.5 |
| 止损至少应距离此 ATR(14) 倍数 | 0.5 |
| 入场价与最近收盘价的最大距离 | 3% |
| 每日亏损限额 | 2% |
| 熔断开关 | 存在名为 `KILL` 的文件时，阻止所有交易 |

<a id="jane-street-rules-inside"></a>
## 内置 Jane Street 规则

规则借鉴自 Jane Street 的公开资料。与 Jane Street 无关联，也未获其背书。Jane Street 不提供面向零售用户的应用或账户（[防范欺诈和冒充的警告](https://www.janestreet.com/fraud-and-impersonation-warnings/)）。

Jane Street 没有发布交易规则手册。以下规则来自其公开资料（[Probability & Markets 指南](https://www.janestreet.com/static/pdfs/trading-interview.pdf)、播客 *Signals and Threads*、技术博客）、前 Jane Street 交易员 Agustin Lebron 所著 *The Laws of Trading*（Wiley，2019；这里根据[这篇书评](https://www.astralcodexten.com/p/your-book-review-the-laws-of-trading)的总结转述），以及标准数学。只有标注 Jane Street 的句子是逐字引用。每条规则都在裁判之后由纯 Python 执行。与硬性规则一样，它们只能阻止交易或缩小仓位，不能放宽限制；缺少回答也会被视为 NO-GO。若干“半仓”规则不会累积执行：仓位只会减半一次。

| # | 规则 | 来源（原文引述或“标准数学”） | 代码的处理方式 |
|---|---|---|---|
| 1 | 数据有问题时默认拒绝 | Jane Street， [Signals and Threads](https://signalsandthreads.com/finding-signal-in-the-noise/)：“数据科学上的粗心会致命” | 入场价、止损价、目标价或 ATR14 缺失，或最新一根 K 线已超过 4 天时，判为 NO-GO |
| 2 | 清楚交易的理由 | 根据 Agustin Lebron（Jane Street 前员工）*The Laws of Trading*（2019）转述：交易之前，先弄清楚自己为什么要交易 | 缺少论点或失效条件时，判为 NO-GO |
| 3 | 说清楚你的优势 | 根据 Lebron 转述：如果几分钟内都说不清自己的优势，那它就不算好优势 | 缺少优势说明，或说明超过 5 句话时，判为 NO-GO |
| 4 | 交易对手是谁？ | Jane Street [指南](https://www.janestreet.com/static/pdfs/trading-interview.pdf)：“逆向选择的意思是，你实际做成的交易比看起来更差” | 除非裁判说出交易对手是谁，以及对方为何与你交易，否则判为 NO-GO |
| 5 | 两个独立的肯定意见 | 仓库中的想法（交易前检查） | 核心模型的计划或委员会意见指向相反方向时，判为 NO-GO；委员会意见中立、分歧、缺失或没有真实的空头论据（只做橡皮图章）时，仓位减半 |
| 6 | 不要追价 | Jane Street 指南（逆向选择） | 若入场价沿交易方向超出最近收盘价 1 ATR 以上，判为 NO-GO |
| 7 | 冷静期 | 仓库中的想法（熔断层级） | 日志中连续亏损 3 次后，24 小时内判为 NO-GO |
| 8 | 持续评估 | 标准数学（Brier score、校准） | 已有 20 个已结算调用后，按命中率 / 预测胜率缩放裁判给出的概率（只会向下调整） |
| 9 | 扣除成本后仍有正期望值 | Jane Street 指南：“如果你知道某物的期望价值，就应该乐于以更低价格买入或以更高价格卖出。”根据 Lebron 转述：若你的成本相对于优势看起来微不足道，那么其中一个估算就是错的 | 计算裁判概率减 0.05 后，以 R 表示的期望值；目标位 1 和目标位 2 各平掉一半，再扣除费用（10 bps）和滑点（0.1 ATR）；EV <= 0 时判为 NO-GO |
| 10 | 绝不高于价值买入 | Jane Street 指南（见上文期望价值）；灵感来自 RasmusCodes/figgie-bot | 多头入场价高于 p x 目标位 1 + (1 - p) x 止损价时，判为 NO-GO（空头情况反向计算） |
| 11 | 按优势确定仓位 | 标准仓位计算法（Kelly/Thorp） | 使用四分之一 Kelly；若允许的仓位小于 1% 规则所限仓位，则进一步缩小；Kelly <= 0 时判为 NO-GO |
| 12 | 只承担有补偿的风险 | 根据 Lebron 转述：只承担能获得补偿的风险，其余风险应对冲 | 裁判列出的任何未获补偿风险（财报、宏观、解锁）都会使仓位减半 |
| 13 | 模型可能记得测试期内容 | Jane Street 博客，[Mitigating memorization in LLMs](https://blog.janestreet.com/mitigating-memorization-in-llms/)：“模型可能会通过调用记忆中的历史结果，在历史基准测试中表现良好” | 除非样本外数据的结束日期晚于 `.env` 中设定的模型截止日期（默认 2026-01-01），否则仓位减半 |
| 14 | 优势会衰减 | 标准做法 | 若回测近期一半的收益低于较早一半的 50%、出现亏损或未报告结果，则仓位减半 |
| 15 | 经清除的 walk-forward 检验 | Jane Street 博客，[Flex Model](https://blog.janestreet.com/flex-model-an-event-driven-feature-engineering-system/)：“同一套特征代码用于实盘和历史模式”；禁运期概念来自 Kaggle Jane Street 解决方案 | 要求 Vibe-Trading 在训练和测试数据之间设置 max(回看期, 持有期) 根 K 线的禁运期；若禁运期较短或未报告，则仓位减半 |
| 16 | 使用流动性好的工具 | 根据 Lebron 转述：通过流动性最好的工具表达风险 | 仓位 <= 20 日平均美元成交额的 1% |
| 17 | 为未曾见过的情况留出余地 | 根据 Lebron 转述：从未发生过的事也可能发生 | 若价格跳空越过止损 2 ATR 将导致资金亏损超过 3%，则缩小仓位 |
| 18 | AI 绝不填写订单 | 仓库中的想法（交易前检查；每个代码和方向仅允许一个订单） | 若任何订单字段与 Python 验证过的计划不同、端点不在允许列表中、现有仓位 + 未完成订单 + 新订单超过 20% 上限，或同一代码和方向已有未完成订单，则 `--paper` 和 `--live` 都会拒绝执行 |
| 19 | 限额不可更改 | 仓库中的想法（智能体不得提高限额） | 限额只能来自 `.env`；裁判输出中的任何额外字段都会被丢弃，提示词也会明确禁止它提出更改限额或禁用熔断开关 |

每条规则、检查结果及其数值都会写入报告。每次实际运行都会向 `reports/journal.csv` 追加一行。`openai-tradingagents score` 会根据之后的日线结算过去的调用（先到达目标位 1、止损未触发即为赢；先触发止损即为输；同一根 K 线同时触及两者则判为输），并输出命中率、预测概率均值、Brier score 和校准表。阈值在 `.env` 中设置（参见 `.env.example`）。

创意来源（未复制代码）：[voyager67/JaneStreet-Agentic-Skills](https://github.com/voyager67/JaneStreet-Agentic-Skills)（Apache-2.0）、[EnriqueKhai/JaneStreetETC22](https://github.com/EnriqueKhai/JaneStreetETC22)（BSD-3-Clause）、[RasmusCodes/figgie-bot](https://github.com/RasmusCodes/figgie-bot)（MIT）、[scaomath/kaggle-jane-street](https://github.com/scaomath/kaggle-jane-street) 和 [evgeniavolkova/kagglejanestreet](https://github.com/evgeniavolkova/kagglejanestreet)（无许可证；仅借鉴想法）。

<a id="data-and-keys"></a>
## 数据和密钥

| 阶段 | 仅有 OpenAI key 或 ChatGPT 登录时 | 可选密钥 |
|---|---|---|
| Vibe-Trading（数据包、委员会） | 通过 yfinance 和无需密钥的公共 API 获取美国股票数据；通过 OKX 公共 API 获取加密货币数据 | Finnhub、Alpha Vantage、Tiingo、FMP、FRED |
| TradingAgents | 使用问题中传入的数据包 | `TAURIC_API_KEY` 可让它自行获取文件、报表和新闻（tauric.ai） |
| ai-hedge-fund 插件 | 关闭 | `FINANCIAL_DATASETS_API_KEY`（financialdatasets.ai） |
| 裁判价格指标 | Yahoo Finance 图表数据，由 Python 计算 | 无 |

Yahoo Finance 数据仅供个人使用。openai-tradingagents 在运行时获取数据，不会存储或再分发这些数据（`reports/` 和缓存目录已加入 git 忽略列表）。

<a id="see-it-on-tradingview"></a>
## 在 TradingView 查看

每次运行还会写入 `reports/<TICKER>_<time>.pine`，这是一个 Pine Script v6 指标文件，其中已填入该次运行的入场价、止损价、目标位 1、目标位 2、判定和信息面板。在 TradingView 中打开 Pine Editor，粘贴该文件，然后点击 **Add to chart**。`openai_tradingagents/pine_template.pine` 是一份价位留空的同款脚本。

<a id="credits"></a>
## 致谢

- 移植自我们自己的仓库 [51bodila/Gemini-TradingAgents](https://github.com/51bodila/Gemini-TradingAgents)（MIT）：使用 Gemini 模型的同款交易团队。
- [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)（MIT）、[TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents)（Apache-2.0）、[virattt/ai-hedge-fund](https://github.com/virattt/ai-hedge-fund)（MIT）、[openai/openai-agents-python](https://github.com/openai/openai-agents-python)（MIT）和 [alpacahq/alpaca-mcp-server](https://github.com/alpacahq/alpaca-mcp-server)（MIT），均作为独立程序调用。
- `mandates/committee.yaml` 遵循 ai-hedge-fund 的 `hedge_fund/fund/example.yaml` 中的授权格式（MIT）。

默认用于研究和模拟交易。只有启用后才会进行实盘交易。非投资建议。

---

<sub>由 <a href="https://x.com/waveking1314">@waveking1314</a> 制作 · awesome-chatgpt-trading 项目的一部分 · 仅供教育用途，不构成投资建议</sub>
