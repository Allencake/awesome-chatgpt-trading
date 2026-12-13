<a id="-contributing"></a>
# 🙌 贡献指南

感谢你帮助打造一个用 ChatGPT 和 Codex 学习交易的最佳免费平台。

<a id="ways-to-help"></a>
## 参与方式

- **修正错误。** 公式有误、链接失效、工具过时？欢迎提交 PR 或 issue。
- **添加策略页面。** 必须引用真实发表的来源（论文、书籍或知名从业者的文章）。
- **添加可运行示例**，放在 `code/strategies/` 中并使用 `qtlib.py`（必须能通过 `--synthetic` 运行）。
- **推荐资源**（库、数据集、课程），请使用[议题模板](.github/ISSUE_TEMPLATE/suggest-a-resource.md)。
- **改进提示词。** 非常欢迎更好的 Ask ChatGPT 提示词。

<a id="rules-for-content"></a>
## 内容规则

1. **用自己的话写。** 不要粘贴论文、书籍、博客或其他清单中的文字。请概述并附上链接。
2. **为每个策略注明来源**：作者、年份、标题、期刊。
3. **如实说明。** 每个策略页面都必须有“失效情形”一节。
4. **不得使用联盟或推荐链接**，不得付费推广，也不得宣称“保证收益”。
5. **使用通俗易懂的中文。** 面向聪明的初学者写作；解释行话，或链接到[术语表](glossary.md)。

<a id="rules-for-code"></a>
## 代码规则

- 信号只能使用过去的数据；交易在下一根 bar 执行；每笔交易都要计入成本。
- 必须能通过 `--synthetic` 离线运行；必须使用共享的 `qtlib.py` 辅助函数。
- 除非有充分理由，否则依赖项仅限 `code/requirements.txt` 中列出的内容。

<a id="using-codex-to-contribute"></a>
## 使用 Codex 参与贡献

在仓库文件夹中运行 `codex` 并尝试：*“阅读 CONTRIBUTING.md 和 strategies/equities/pairs-trading.md，然后按照相同结构起草一个关于 [strategy] 的新策略页面，并引用原始论文。”* 提交 PR 前，务必自行核实事实和引用。

<a id="credit"></a>
## 致谢

贡献者将在发布说明中致谢，并由 [@waveking1314](https://x.com/waveking1314) 在 𝕏 上致谢。

---

<div align="center">

**[🗺️ 学习路线图](learning-map/README.md)** · **[🏠 首页](README.md)** · **[📈 策略](strategies/README.md)** · **[🤖 用 ChatGPT 进行交易](chatgpt/README.md)**

[![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>由 <a href="https://x.com/waveking1314">@waveking1314</a> 制作 · 在 <a href="https://hft.md">hft.md</a> 学习数学 · 仅供教育用途，不构成财务建议</sub>


</div>
