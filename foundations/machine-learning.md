<sub>[基础](README.md)</sub>

<a id="-machine-learning-for-traders-without-fooling-yourself"></a>
# 🤖 交易者的机器学习（别骗了自己）

机器学习在金融里既强大又危险：市场噪声大，数据有限，未来也不像过去。关键能力不是花哨的模型，而是**验证**。

---

<a id="the-core-problem-signal-to-noise"></a>
## 核心问题：信噪比

在图像识别里，信号很强。在收益里，可预测的部分非常小（R² 为 1% 就可能很有价值）。灵活的模型会很乐意把噪声背下来。

<a id="biasvariance-trade-off"></a>
## 偏差与方差的权衡

- **高偏差：** 太简单，漏掉真实结构（欠拟合）。
- **高方差：** 太灵活，拟合了噪声（过拟合）。
- 金融通常对高方差惩罚更重，所以优先用简单、带正则化的模型。

📘 [第 08 课 · 最小二乘 vs kNN](https://hft.md/learn/least-squares-vs-knn/) · [第 09 课 · 偏差与方差](https://hft.md/learn/bias-variance/)

<a id="regularisation"></a>
## 正则化

岭回归（L2）把系数往零收缩；Lasso（L1）把很多系数直接变成零（相当于特征选择）。两者都用一点点偏差换来大幅降低的方差。

📘 [第 11 课 · 岭回归与 Lasso](https://hft.md/learn/regularization/) · [岭回归](https://hft.md/formulas/regression/ridge/) · [Lasso](https://hft.md/formulas/regression/lasso/)

<a id="pca"></a>
## PCA

找出能解释许多相关序列大部分变化的少数几个方向（比如几百只股票背后的「市场」「行业」「利率」因子）。用于[统计套利](../strategies/equities/pca-statistical-arbitrage.md)、收益率曲线建模和风险模型。

📘 [第 12 课 · PCA（3D）](https://hft.md/learn/pca/)

<a id="validation-done-right"></a>
## 正确的验证

| ❌ 错误 | ✅ 正确 |
|---|---|
| 在时间序列上做随机 K 折交叉验证 | **滚动前进**或**带清洗和隔离期**的交叉验证 |
| 用未来数据计算特征（全样本 z 分数） | 只用扩展窗口或滚动窗口 |
| 在测试集上调参，然后再报告它 | 分开训练集、验证集和没碰过的测试集 |
| 标签在训练集和测试集之间重叠 | 清洗重叠样本，并加隔离期 |
| 报告准确率 | 报告**扣除成本后**的盈亏、夏普比率、换手率 |

工具：[研究工作流](../chatgpt/workflows.md)里有一个可以交给 Codex 的滚动前进步骤，[`code/`](../code/README.md) 里的脚本默认也会保留一段没碰过的留出样本。


[![Ask ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E6%95%99%E6%88%91%E6%9C%BA%E5%99%A8%E5%AD%A6%E4%B9%A0%E4%BA%A4%E6%98%93%E6%A8%A1%E5%9E%8B%E7%9A%84%E6%BB%9A%E5%8A%A8%E5%89%8D%E8%BF%9B%E9%AA%8C%E8%AF%81%E5%92%8C%E5%B8%A6%E6%B8%85%E6%B4%97%E7%9A%84%20k%20%E6%8A%98%E4%BA%A4%E5%8F%89%E9%AA%8C%E8%AF%81%E3%80%82%E8%A7%A3%E9%87%8A%E4%B8%BA%E4%BB%80%E4%B9%88%E9%9A%8F%E6%9C%BA%20K%20%E6%8A%98%E5%9C%A8%E6%97%B6%E9%97%B4%E5%BA%8F%E5%88%97%E4%B8%8A%E4%BC%9A%E6%B3%84%E9%9C%B2%E4%BF%A1%E6%81%AF%EF%BC%8C%E7%84%B6%E5%90%8E%E5%86%99%E4%B8%80%E6%AE%B5%20Python%EF%BC%88scikit-learn%20%2B%20pandas%EF%BC%89%EF%BC%8C%E5%AF%B9%E4%B8%80%E4%B8%AA%E7%94%A8%205%20%E4%B8%AA%E6%BB%9E%E5%90%8E%E7%89%B9%E5%BE%81%E9%A2%84%E6%B5%8B%E4%B8%8B%E5%91%A8%E6%94%B6%E7%9B%8A%E7%9A%84%E5%B2%AD%E5%9B%9E%E5%BD%92%E5%81%9A%E6%BB%9A%E5%8A%A8%E5%89%8D%E8%BF%9B%E8%AF%84%E4%BC%B0%EF%BC%8C%E5%B9%B6%E6%8A%A5%E5%91%8A%E6%89%A3%E9%99%A4%2010%20%E4%B8%AA%E5%9F%BA%E7%82%B9%E6%88%90%E6%9C%AC%E5%90%8E%E7%9A%84%E6%A0%B7%E6%9C%AC%E5%A4%96%E5%A4%8F%E6%99%AE%E6%AF%94%E7%8E%87%E3%80%82)

<a id="a-sane-ml-research-loop"></a>
## 一个靠谱的机器学习研究流程

1. 先从一个不用机器学习的**基准**开始（比如一条简单的动量规则）。
2. 一次加入一类特征；每一类都要有经济学上的理由。
3. 先用带正则化的线性模型。只有线性模型明显有效时，再试树模型或 boosting。
4. 滚动前进，扣除成本，和基准比较。如果机器学习在样本外跑不赢基准，就保留基准。

<a id="further-reading"></a>
## 延伸阅读

- López de Prado, *Advances in Financial Machine Learning* (Wiley, 2018)
- Jansen, *Machine Learning for Algorithmic Trading* (Packt, 2nd ed. 2020)
- 更多见[书单](../learn/books.md)和 [hft.md 量化书架](https://hft.md/quant-books/)

---

**下一页：** [🎢 期权数学 →](options-math.md)

> [!TIP]
> **觉得有用？** 我几乎每天都会在 𝕏 上发布新的免费量化 / AI 交易资源。  
> [![Follow @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 3D 数学课在 **[hft.md](https://hft.md)**

---

<div align="center">

**[🗺️ 学习地图](../learning-map/README.md)** · **[🏠 首页](../README.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 用 ChatGPT 做交易](../chatgpt/README.md)**

[![Follow @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>整理维护 <a href="https://x.com/waveking1314">@waveking1314</a> · 数学课在 <a href="https://hft.md">hft.md</a> · 仅供学习，不构成投资建议</sub>

</div>
