# 人整合素 α5β1 候选肽的设计与复核

[返回项目首页](../README.md) · [查看结果与统计口径](evidence.md) · [查看单页图](../figures/overview.png)

我们关心两个可以分开检验的问题。把一条短肽的氨基酸重新排列，计算评分会怎样变化？把受体换成另一种构象后，短肽还能否落在相似位置，并接触相似的受体残基？

## 🧭 从序列到两条分析路线

```mermaid
flowchart TB
    accTitle: 候选肽生成、筛选和复核
    accDescr: 以单个受体亚基的序列区段生成候选肽。结构路线评估部分候选，BindCraft 函数复核已有序列和模型。两条路线共享部分输入。
    target["α5 或 β1 的序列区段"] --> peptides["PepMLM 生成 65 条有效序列"]
    peptides --> pool["胞外候选池 27 条"]
    pool --> batch["首批 9 条代表"]
    batch --> models["ColabFold 单亚基预测"]
    batch --> dock["双亚基受体局部对接"]
    dock --> controls["同组成打乱对照"]
    dock --> pose["跨构象姿态比较"]
    peptides --> audit["BindCraft 固定序列检查"]
    models --> geometry["已有模型的界面几何复核"]
    audit --> geometry
    classDef inputs fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a5f
    classDef paired fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    classDef review fill:#fef9c3,stroke:#ca8a04,stroke-width:2px,color:#713f12
    class target,peptides,pool,batch inputs
    class controls,pose paired
    class audit,geometry review
```

*流程图展示资料之间的关系。BindCraft 对序列的检查覆盖全部 65 条，几何复核只使用已有坐标。*

## 🧬 如何得到首批代表

PepMLM 根据给定的靶序列预测被遮盖的短肽残基。[^pep] 本项目将人整合素 α5 和 β1 的不同序列区段分别作为输入，共设置 10 个输入分支。模型在这一步只看到一段序列。它无法据此给出两个亚基之间的相对位置，也无法定位结合位点。

| 阶段 | 数量 | 如何理解 |
| --- | ---: | --- |
| 正式采样 | 80 次 | 其中 15 次输出含非标准字符 |
| 有效短肽 | 65 条 | 长度均为 15 个残基，序列互不相同 |
| 胞外候选池 | 27 条 | 来自胞外输入，且未触发本批的序列性质标记 |
| 首批代表 | 9 条 | 结合序列差异选取代表，其他候选保留供复核 |

后续还从胞外候选池补充检查了 4 条不同的储备候选。为保持比较条件一致，首页只报告首批 9 条的对接排序。

## 🔬 结构路线能回答什么

**单亚基预测。** 每条首批短肽分别与其来源亚基的胞外段配对，通过 ColabFold 生成两个模型，共 18 个。[^cf] 我们检查肽链的局部预测置信度，以及不同预测中肽所接触的受体区域是否一致。局部置信度较低时，单一模型不足以可靠定位短肽。

**双亚基受体局部对接。** 以实验解析的 4WK2 受体结构为背景，改变短肽的起始形状、区域和方向，使用 HADDOCK/CNS 局部精修并评分。[^pdb] [^had] 首批得到 432 个对接终点。固定受体有利于在相同背景下比较序列，但限制了受体构象探索。这里没有通过分子动力学轨迹测量结合稳定性。

**对照和跨构象比较。** 对照保留氨基酸组成并改变排列，用来检查评分差异。再换用 7NXD 构象，比较两组受体对齐后短肽的位置和残基接触。两项分析分别考察分数与空间一致性。[查看比较结果](evidence.md)

## 🔍 BindCraft 在这里做了什么

本项目调用 BindCraft 的部分检查函数，保留已有序列并复核模型几何。[^bc]

| 检查 | 能发现什么 | 局限 |
| --- | --- | --- |
| 固定序列审阅 | 记录 65 条短肽的序列特征 | 不能据此推断亲和力 |
| 已有模型的界面接触 | 查看短肽中有多少残基接近受体 | 空间重叠也可能制造大量接触 |
| 跨链重原子距离 | 识别距离过近、需要谨慎解释的模型 | 局部几何合理也不能证明直接结合 |

18 个单亚基模型中有 14 个出现过近的跨链重原子对。我们因此同时查看接触与重叠，避免单凭接触数给模型排序。置信度沿用既有 ColabFold 输出。本批没有执行 BindCraft 从头设计、序列重设计、独立复预测或整套 PyRosetta 终筛。两条路线共享部分输入，不能视为两次独立验证。

## 📚 公开方法与结构来源

以下资料说明工具原理和受体结构。本文的样本数量与结果来自本项目的计算汇总。

[^pep]: [PepMLM 原始论文](https://doi.org/10.1038/s41587-025-02761-2)
[^cf]: [ColabFold 原始论文](https://pubmed.ncbi.nlm.nih.gov/35637307/)
[^pdb]: RCSB PDB 的 [4WK2](https://www.rcsb.org/structure/4WK2) 和 [7NXD](https://www.rcsb.org/structure/7NXD)。
[^had]: [HADDOCK3 评分模块说明](https://www.bonvinlab.org/haddock3-user-manual/modules/scoring.html)
[^bc]: [BindCraft 原始论文](https://pubmed.ncbi.nlm.nih.gov/40866699/) 与 [BindCraft 界面检查函数](https://github.com/martinpacesa/BindCraft/blob/7713aa0d0d351e4117a8befeb8541f3a8ebd3368/functions/biopython_utils.py)。
