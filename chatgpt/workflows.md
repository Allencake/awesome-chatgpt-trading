<sub>[面向交易的 ChatGPT](README.md)</sub>

<a id="-research-workflows-with-chatgpt-and-codex"></a>
# 🔁 使用 ChatGPT 和 Codex 开展研究工作流

一套可重复的流程，帮助你从一个粗略想法走到获准进行模拟交易的策略。每一步都附有 ChatGPT 提示词，适用时还会提供 Codex 命令或本仓库的 [Codex 技能](README.md#this-repo-is-codex-ready)（`$backtest`、`$critique`）。

```mermaid
flowchart LR
    A[1 · 想法 → 规格] --> B[3 · 回测]
    P[2 · 论文 → 规则] --> B
    B --> C[4 · 滚动前推]
    C --> D[5 · 独立审查]
    D -->|修复| B
    D -->|通过| E[6 · 模拟交易]
    E --> F[7 · 复盘与日志]
    F -->|符合标准| G[小规模实盘]
```

---

<a id="1-idea--spec"></a>
## 1. 想法 → 规格

把“买入正在上涨的东西”转化为精确、可检验的规则：标的范围、信号、入场、出场、仓位大小、再平衡、成本，以及什么结果会证明它不成立。

[![询问 ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E5%B8%AE%E6%88%91%E6%8A%8A%E4%B8%80%E4%B8%AA%E4%BA%A4%E6%98%93%E6%83%B3%E6%B3%95%E6%95%B4%E7%90%86%E6%88%90%E4%B8%80%E4%BB%BD%E4%B8%80%E9%A1%B5%E7%9A%84%E7%AD%96%E7%95%A5%E8%A7%84%E6%A0%BC%E3%80%82%E6%AF%8F%E6%AC%A1%E5%8F%AA%E9%97%AE%E6%88%91%E4%B8%80%E4%B8%AA%E9%97%AE%E9%A2%98%EF%BC%8C%E5%86%85%E5%AE%B9%E6%B6%B5%E7%9B%96%EF%BC%9A%E6%A0%87%E7%9A%84%E8%8C%83%E5%9B%B4%E3%80%81%E4%BF%A1%E5%8F%B7%EF%BC%88%E7%B2%BE%E7%A1%AE%E5%85%AC%E5%BC%8F%EF%BC%89%E3%80%81%E5%85%A5%E5%9C%BA%E3%80%81%E5%87%BA%E5%9C%BA%E3%80%81%E4%BB%93%E4%BD%8D%E8%A7%84%E6%A8%A1%E3%80%81%E5%86%8D%E5%B9%B3%E8%A1%A1%E9%A2%91%E7%8E%87%E3%80%81%E6%88%90%E6%9C%AC%E3%80%81%E6%95%B0%E6%8D%AE%E6%9D%A5%E6%BA%90%E3%80%81%E5%9F%BA%E5%87%86%EF%BC%8C%E4%BB%A5%E5%8F%8A%E4%BB%80%E4%B9%88%E7%BB%93%E6%9E%9C%E4%BC%9A%E8%AE%A9%E6%88%91%E6%94%BE%E5%BC%83%E8%BF%99%E4%B8%AA%E6%83%B3%E6%B3%95%E3%80%82%E5%AE%8C%E6%88%90%E5%90%8E%EF%BC%8C%E4%BB%A5%20Markdown-%E6%A0%BC%E5%BC%8F%E8%BE%93%E5%87%BA%E5%AE%8C%E6%95%B4%E8%A7%84%E6%A0%BC%E3%80%82)

🧰 在 Codex 中，`$backtest` 技能会从这套规格访谈开始，然后写入 `research/<short-name>-spec.md`。

<a id="2-paper--rules"></a>
## 2. 论文 → 规则

阅读研究论文（或热门帖子串），提取精确规则、标注假设，并制定复现计划。

[![询问 ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E6%88%91%E4%BC%9A%E7%B2%98%E8%B4%B4%E4%B8%80%E7%AF%87%E9%87%8F%E5%8C%96%E7%A0%94%E7%A9%B6%E8%AE%BA%E6%96%87%EF%BC%88%E6%88%96%E5%85%B6%E6%91%98%E8%A6%81%E5%92%8C%E6%96%B9%E6%B3%95%E9%83%A8%E5%88%86%EF%BC%89%E3%80%82%E8%AF%B7%E6%8F%90%E5%8F%96%EF%BC%9A%E7%B2%BE%E7%A1%AE%E4%BA%A4%E6%98%93%E8%A7%84%E5%88%99%E3%80%81%E6%89%80%E7%94%A8%E6%95%B0%E6%8D%AE%E5%92%8C%E6%A0%87%E7%9A%84%E8%8C%83%E5%9B%B4%E3%80%81%E6%A0%B7%E6%9C%AC%E6%97%B6%E6%AE%B5%E3%80%81%E6%8A%A5%E5%91%8A%E7%9A%84%E7%BB%A9%E6%95%88%EF%BC%88Sharpe%E3%80%81%E6%94%B6%E7%9B%8A%E3%80%81t-%E7%BB%9F%E8%AE%A1%E9%87%8F%EF%BC%89%E3%80%81%E5%A4%8D%E7%8E%B0%E6%97%B6%E5%BF%85%E9%A1%BB%E8%87%AA%E8%A1%8C%E5%81%9A%E5%87%BA%E7%9A%84%E6%89%80%E6%9C%89%E5%81%87%E8%AE%BE%E3%80%81%E7%AD%96%E7%95%A5%E5%8F%AF%E8%A1%8C%E7%9A%84%E7%BB%8F%E6%B5%8E%E9%80%BB%E8%BE%91%EF%BC%8C%E4%BB%A5%E5%8F%8A%E5%8C%85%E5%90%AB%E6%A0%B7%E6%9C%AC%E5%A4%96%E6%B5%8B%E8%AF%95%E7%9A%84%E5%A4%8D%E7%8E%B0%E8%AE%A1%E5%88%92%E3%80%82%E6%8C%87%E5%87%BA%E4%BB%BB%E4%BD%95%E5%8F%AF%E8%83%BD%E6%B6%89%E5%8F%8A%E6%95%B0%E6%8D%AE%E6%8C%96%E6%8E%98%E7%9A%84%E5%9C%B0%E6%96%B9%E3%80%82%E7%AD%89%E6%88%91%E7%B2%98%E8%B4%B4%E3%80%82)

🧰 论文很长？把 PDF 附在 ChatGPT 对话中，或者放进项目文件夹后让 Codex 阅读。

<a id="3-backtest"></a>
## 3. 回测

用可靠的默认设置实现规格：下一根 bar 执行、计入成本、留出样本。

**▶ 在 Codex 中运行**（在仓库文件夹中，`git clone` 后）：

```bash
codex "阅读 backtesting/checklist.md 和 code/qtlib.py。请让我提供策略规格（如果 my-strategy-spec.md 存在，则使用该文件）。使用 qtlib 将策略实现为 code/strategies/ 下的新脚本，先使用 --synthetic 运行，再使用真实数据运行，并向我展示结果表。"
```

🧰 Codex 中的 `$backtest` 技能 · [回测检查清单](../backtesting/checklist.md) · [12 个常见陷阱](../backtesting/pitfalls.md) · 运行时间长？使用[持续模式](getting-started.md#persistent-mode-for-long-backtests)

<a id="4-walk-forward"></a>
## 4. 滚动前推

只用历史数据选择参数，向前推进一个区间后重复，并将样本外区间拼接成一条曲线。

[![询问 ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E7%94%A8%20Python%20%E4%B8%BA%E7%A7%BB%E5%8A%A8%E5%B9%B3%E5%9D%87%E7%BA%BF%E4%BA%A4%E5%8F%89%E7%AD%96%E7%95%A5%E7%BC%96%E5%86%99%E6%BB%9A%E5%8A%A8%E5%89%8D%E6%8E%A8%E4%BC%98%E5%8C%96%EF%BC%9A%E8%AE%AD%E7%BB%83%E7%AA%97%E5%8F%A3%203%20%E5%B9%B4%EF%BC%8C%E6%B5%8B%E8%AF%95%E7%AA%97%E5%8F%A3%201%20%E5%B9%B4%EF%BC%8C%E6%BB%9A%E5%8A%A8%E5%89%8D%E6%8E%A8%EF%BC%9B%E6%AF%8F%E4%B8%80%E6%AD%A5%E9%83%BD%E9%80%89%E5%87%BA%E5%9C%A8%E8%AE%AD%E7%BB%83%E7%AA%97%E5%8F%A3%E4%B8%AD%20Sharpe%20%E6%9C%80%E9%AB%98%E7%9A%84%E5%BF%AB%E7%BA%BF%2F%E6%85%A2%E7%BA%BF%E5%91%A8%E6%9C%9F%EF%BC%8C%E7%84%B6%E5%90%8E%E4%BB%85%E5%B0%86%E5%AE%83%E4%BB%AC%E5%BA%94%E7%94%A8%E4%BA%8E%E4%B8%8B%E4%B8%80%E4%B8%AA%E6%B5%8B%E8%AF%95%E7%AA%97%E5%8F%A3%E3%80%82%E5%B0%86%E6%89%80%E6%9C%89%E6%B5%8B%E8%AF%95%E7%AA%97%E5%8F%A3%E6%8B%BC%E6%8E%A5%E6%88%90%E4%B8%80%E6%9D%A1%E8%B5%84%E4%BA%A7%E6%9B%B2%E7%BA%BF%EF%BC%8C%E5%B9%B6%E4%B8%8E%E6%A0%B7%E6%9C%AC%E5%86%85%E4%BC%98%E5%8C%96%E6%9B%B2%E7%BA%BF%E5%AF%B9%E6%AF%94%E3%80%82%E8%A7%A3%E9%87%8A%E4%B8%A4%E8%80%85%E7%9A%84%E5%B7%AE%E8%B7%9D%E3%80%82)

🧰 滚动前推网格计算可能需要一段时间：在 Codex 中，[持续模式](getting-started.md#persistent-mode-for-long-backtests)可以让 GPT-6.3 Astra 连续处理同一任务数小时。

<a id="5-skeptic-review"></a>
## 5. 独立审查

找一位独立且严格的审查者，最好使用一个没参与编写代码的新 ChatGPT 对话或 Codex 会话。

[![询问 ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E4%BD%A0%E6%98%AF%E4%B8%80%E5%AE%B6%E9%87%8F%E5%8C%96%E5%9F%BA%E9%87%91%E7%9A%84%E6%80%80%E7%96%91%E6%B4%BE%E6%8A%95%E8%B5%84%E7%BB%8F%E7%90%86%E3%80%82%E6%88%91%E4%BC%9A%E7%B2%98%E8%B4%B4%E7%AD%96%E7%95%A5%E8%A7%84%E6%A0%BC%E3%80%81%E4%BB%A3%E7%A0%81%E5%92%8C%E7%BB%93%E6%9E%9C%E3%80%82%E8%AF%B7%E6%8E%92%E6%9F%A5%E6%9C%AA%E6%9D%A5%E6%95%B0%E6%8D%AE%E6%B3%84%E6%BC%8F%E3%80%81%E7%94%9F%E5%AD%98%E5%81%8F%E5%B7%AE%E3%80%81%E6%88%90%E6%9C%AC%E9%81%97%E6%BC%8F%E3%80%81%E4%B8%8D%E5%8F%AF%E8%83%BD%E7%9A%84%E6%88%90%E4%BA%A4%E3%80%81%E8%BF%87%E5%BA%A6%E6%8B%9F%E5%90%88%E3%80%81%E5%B8%82%E5%9C%BA%E7%8A%B6%E6%80%81%E4%BE%9D%E8%B5%96%E5%92%8C%E9%9A%90%E5%90%AB%20beta%E3%80%82%E8%BE%93%E5%87%BA%EF%BC%9A%E7%BB%93%E8%AE%BA%EF%BC%88%E9%80%9A%E8%BF%87%20%2F%20%E4%BF%AE%E6%94%B9%20%2F%20%E6%8B%92%E7%BB%9D%EF%BC%89%E3%80%81%E4%B8%A5%E9%87%8D%E7%A8%8B%E5%BA%A6%E6%8E%92%E5%90%8D%E7%9A%84%E5%89%8D%205%20%E4%B8%AA%E9%97%AE%E9%A2%98%EF%BC%8C%E4%BB%A5%E5%8F%8A%E8%A6%81%E8%BF%90%E8%A1%8C%E7%9A%84%E7%B2%BE%E7%A1%AE%E6%B5%8B%E8%AF%95%E3%80%82%E4%B8%8D%E8%A6%81%E5%AE%A2%E6%B0%94%E3%80%82%E7%AD%89%E6%88%91%E7%B2%98%E8%B4%B4%E3%80%82)

🧰 Codex 的 `$critique <file>` 技能 · [怀疑派自定义智能体](mcp-skills-agents.md#-custom-agents-subagents)

<a id="6-paper-trading"></a>
## 6. 模拟交易

将策略接入模拟账户，并实现幂等订单、每日亏损熔断开关和日志记录。

[![询问 ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E4%B8%BA%E6%88%91%E7%9A%84%E6%97%A5%E9%A2%91%E5%86%8D%E5%B9%B3%E8%A1%A1%E7%AD%96%E7%95%A5%E8%AE%BE%E8%AE%A1%E4%B8%80%E5%A5%97%E4%BD%BF%E7%94%A8%E5%88%B8%E5%95%86%E6%A8%A1%E6%8B%9F%E8%B4%A6%E6%88%B7%20API%EF%BC%88%E4%BE%8B%E5%A6%82%20Alpaca%EF%BC%89%E7%9A%84%E6%A8%A1%E6%8B%9F%E4%BA%A4%E6%98%93%E6%96%B9%E6%A1%88%E3%80%82%E5%8C%85%E5%90%AB%EF%BC%9A%E6%AF%8F%E6%97%A5%E8%B0%83%E5%BA%A6%E5%99%A8%E3%80%81%E7%9B%AE%E6%A0%87%E6%9D%83%E9%87%8D%E8%AE%A1%E7%AE%97%E3%80%81%E4%B8%8E%E5%BD%93%E5%89%8D%E4%BB%93%E4%BD%8D%E6%AF%94%E8%BE%83%E5%B7%AE%E5%BC%82%E3%80%81%E5%B9%82%E7%AD%89%E8%AE%A2%E5%8D%95%E6%8F%90%E4%BA%A4%E3%80%81%E6%AF%8F%E6%97%A5%E4%BA%8F%E6%8D%9F%E7%86%94%E6%96%AD%E5%BC%80%E5%85%B3%E3%80%81%E5%B0%86%E6%AF%8F%E7%AC%94%E8%AE%A2%E5%8D%95%E5%92%8C%E6%88%90%E4%BA%A4%E8%AE%B0%E5%BD%95%E5%88%B0%20CSV%EF%BC%8C%E4%BB%A5%E5%8F%8A%E6%97%A5%E7%BB%93%E6%8A%A5%E5%91%8A%E3%80%82%E7%BB%99%E6%88%91%20Python%20%E4%BB%A3%E7%A0%81%E6%A1%86%E6%9E%B6%EF%BC%8C%E6%B8%85%E6%99%B0%E6%A0%87%E5%87%BA%E5%BE%85%E5%AE%8C%E6%88%90%E9%A1%B9%EF%BC%8C%E5%B9%B6%E8%A7%A3%E9%87%8A%E5%A4%B1%E8%B4%A5%E6%83%85%E5%86%B5%E3%80%82)

🧰 [Alpaca 工具](https://quants.md/brokers/alpaca/)（免费模拟账户） · [MCP 服务器](mcp-skills-agents.md) · 请先阅读[风控护栏](guardrails.md)

<a id="7-review--journal"></a>
## 7. 复盘与日志

将实盘或模拟成交与回测对比，跟踪滑点和错误，并每天记录一条经验。

[![询问 ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E4%B8%BA%E7%B3%BB%E7%BB%9F%E4%BA%A4%E6%98%93%E8%80%85%E5%88%9B%E5%BB%BA%E4%B8%80%E4%BB%BD%E4%BA%A4%E6%98%93%E6%97%A5%E5%BF%97%E6%A8%A1%E6%9D%BF%EF%BC%88CSV%20%E5%88%97%EF%BC%8B%20Markdown%20%E6%97%A5%E5%BA%A6%E5%A4%8D%E7%9B%98%EF%BC%89%EF%BC%9A%E8%AE%A1%E5%88%92%E5%85%A5%E5%9C%BA%E4%B8%8E%E5%AE%9E%E9%99%85%E5%85%A5%E5%9C%BA%E3%80%81%E4%BB%A5%20bps%20%E8%AE%A1%E7%9A%84%E6%BB%91%E7%82%B9%E3%80%81R-%E5%80%8D%E6%95%B0%E3%80%81%E6%98%AF%E5%90%A6%E9%81%B5%E5%AE%88%E8%A7%84%E5%88%99%E3%80%81%E9%94%99%E8%AF%AF%E7%B1%BB%E5%88%AB%E3%80%81%E6%83%85%E7%BB%AA%E5%92%8C%E4%B8%80%E6%9D%A1%E7%BB%8F%E9%AA%8C%E3%80%82%E7%84%B6%E5%90%8E%E7%BC%96%E5%86%99%20Python%20%E4%BB%A3%E7%A0%81%EF%BC%8C%E4%BB%8E%E8%BF%99%E4%BB%BD%20CSV%20%E6%B1%87%E6%80%BB%E8%83%9C%E7%8E%87%E3%80%81%E6%9C%9F%E6%9C%9B%E5%80%BC%E3%80%81%E5%B9%B3%E5%9D%87%E6%BB%91%E7%82%B9%EF%BC%8C%E4%BB%A5%E5%8F%8A%E6%88%91%E4%BB%A3%E4%BB%B7%E6%9C%80%E9%AB%98%E7%9A%84%203%20%E7%B1%BB%E9%94%99%E8%AF%AF%E3%80%82)

🧰 将交易日志 CSV 保存在项目中，然后让 Codex 每周汇总：`codex "汇总 journal.csv：胜率、期望值、滑点，以及我代价最高的 3 类错误"`

---

<a id="graduation-rule-write-yours-before-you-start"></a>
## 达标规则（开始前写下你的标准）

> 只有在完成 **≥ 30 笔模拟交易**（或满 2 个月）后，我才会开始实盘；模拟 Sharpe 与回测相差不超过一半，平均滑点低于我的成本假设，最近 2 周没有违反规则，并且仓位足够小，即使触发熔断开关造成全部亏损，也不会超过我净资产的 2%。

> [!TIP]
> **喜欢这个项目吗？** 我几乎每天都会在 𝕏 上分享一个免费的量化或 AI 交易资源。  
> [![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 3D 数学见 **[hft.md](https://hft.md)**

---

<div align="center">

**[🗺️ 学习路线图](../learning-map/README.md)** · **[🏠 首页](../README.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 面向交易的 ChatGPT](../chatgpt/README.md)**

[![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>由 <a href="https://x.com/waveking1314">@waveking1314</a> 制作 · 在 <a href="https://hft.md">hft.md</a> 学习数学 · 仅供教育用途，不构成财务建议</sub>


</div>
