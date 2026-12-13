<a id="agentsmd-trading-research-project-template"></a>
# AGENTS.md：交易研究项目模板

<!--
将此文件复制到你自己的策略研究项目根目录，命名为 AGENTS.md，并编辑方括号中的内容。
Codex 会在开始处理该文件夹前自动读取 AGENTS.md。
模板来自 awesome-chatgpt-trading，原作者：@51bodila；中文版：https://github.com/Allencake/awesome-chatgpt-trading
Codex 的技能、自定义代理和 MCP 配置：https://github.com/Allencake/awesome-chatgpt-trading/blob/main/chatgpt/mcp-skills-agents.md
-->

<a id="project"></a>
## 项目
- 目标：[例如：研究一套针对 10 只高流动性 ETF 的月度趋势跟踪策略]
- 市场：[美国 ETF / NSE 股票 / BTC 和 ETH 永续合约]
- 阶段：[研究 | 模拟交易 | 小规模实盘]
- 负责人经验：[初级 / 中级 / 高级]

<a id="research-rules-non-negotiable"></a>
## 研究规则（不可妥协）
1. 信号只能使用当时已知的信息。交易在**下一根 bar**执行。
2. 每笔交易都计入成本：[股票 10] 个基点、[加密货币 20] 个基点；相关情况下还要计入借贷/资金费率成本。
3. 基本面和事件数据按其**发布日期**使用。
4. 股票池必须采用时点数据；否则明确说明存在幸存者偏差。
5. 保留一段未经触碰的样本外数据：在最终测试前，不得使用 [YYYY-MM-DD] 之后的数据做任何决策。
6. 报告扣费前和扣费后的结果、全样本和样本外结果、t 统计量、最大回撤及换手率。
7. 在 `research/log.md` 中记录尝试过的每个变体。
8. 参数尽量简单、取整；宣称存在超额收益前，先展示参数敏感性表。

<a id="safety-rules"></a>
## 安全规则
- 除非环境变量 `[TRADING_LIVE]=1` **且**我在聊天中确认，否则绝不下实盘订单。
- 绝不将密钥写入文件或命令。密钥只能从环境变量读取。
- 单笔订单名义金额上限：[$500]。触发停止交易的每日最大亏损： [2%]。
- 调用任何券商或交易所工具前先询问。
- 所有订单都必须经过同一个函数，由该函数强制执行仅模拟交易开关、金额上限和每日亏损熔断机制。绝不绕过该函数。
- 在本项目设置了实盘密钥时，绝不运行长时间无人值守的任务（例如持久模式）。

<a id="conventions"></a>
## 约定
- 数据缓存：`data/`（parquet）。代码：`src/`。研究笔记：`research/`。结果：`results/`。
- Python [3.11+]、pandas、numpy；使用 pytest 运行测试。声称功能正常前先运行测试。

<a id="how-to-help-me"></a>
## 如何协助我
- 先制定计划；涉及较大改动时，等我确认后再继续。小改动除外。
- 运行代码并展示真实输出；绝不编造数字。
- 结果好得令人难以置信时，先假设存在 bug 并排查。
- 在我确定策略前，先提出反方论据。
