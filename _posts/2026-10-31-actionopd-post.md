---
title: "蒸馏Agent，学决策而非抄Token！清华提出动作级在线蒸馏ActionOPD"
date: 2026-10-31
---

在多轮工具调用与复杂环境交互中，大语言模型正加速以 Agent 形态落地。受限于前沿大模型高昂的推理成本，如何将其决策能力迁移至轻量级模型，成为当前 Agent 研究的重要课题。

然而，不同于单轮文本生成，Agent 的每一步输出都会改变环境状态并影响后续轨迹，这引出了两个基本问题：

1. **在什么状态监督？** 是在教师走出的预设轨迹上，还是在学生实际遇到的状态上？
2. **以什么粒度对齐？** 是逐 Token 拟合词表分布，还是在更高层的“动作语义”上对齐决策？

围绕这两个问题，清华大学研究团队提出了 **ActionOPD（Action-level On-Policy Distillation）**：在**学生实际访问**的状态下，以高层“**语义动作**”作为监督单元，在规避状态分布偏移的同时，实现了教师决策监督与学生 Token 表达的彻底解耦。

![ActionOPD 项目介绍：Distilling Decisions, Not Tokens](/images/news/2026-10-31-actionopd.png)

- 论文标题：ActionOPD: Distilling Decisions, Not Tokens
- 作者团队：清华大学 Huining Yuan\*、Xiangmin Yi\*、Zelai Xu、Zixu Wang、Xinlei Chen、Xiao-Ping Zhang†、Yu Wang†、Chao Yu†
- [论文链接](https://arxiv.org/abs/2610.19820)
- [项目主页](https://thu-nics.github.io/ActionOPD/)
- [开源代码](https://github.com/thu-nics/ActionOPD)
- [模型权重](https://huggingface.co/collections/nics-efc/actionopd)

[查看详细报道](https://mp.weixin.qq.com/s/IX2R7pRSkuOAEvb6dB9DBw)
