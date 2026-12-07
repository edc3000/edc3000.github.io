---
title: "线性注意力：从核技巧到 Gated DeltaNet"
date: 2026-11-04
description: "线性注意力怎么把 softmax 注意力的平方复杂度降到线性:相似度换成特征内积、改变乘法顺序;因果形式就是以矩阵为状态的 RNN,推理不再有随长度增长的 KV cache;训练用分块并行;容量有限、检索弱的原因;RetNet、Lightning-2、Mamba2、GLA、DeltaNet、Gated DeltaNet、KDA 的状态更新对比与 delta rule 的在线回归解释;系统盘点主流基模路线全景——线性混合阵营(Qwen3-Next/3.5/3.6、Kimi Linear/K3、混元 TurboS、Nemotron-H/3、百灵 Ling-2.5)、三代折返样本(MiniMax-01/M1 → M2 全注意力 → M3 块级稀疏 MSA)与 Softmax 压缩稀疏阵营(DeepSeek V2–V4.1、GLM-5/5.2)。配手算、开销与记忆容量交互实验、路线全景图、PyTorch 代码与高频追问。"
tags: ["llm", "线性注意力", "deltanet", "kda", "mamba", "长上下文", "架构", "qwen", "kimi", "deepseek", "glm", "minimax", "面试"]
order: 13
embed: "/reports/interview/linear-attention.html"
---
