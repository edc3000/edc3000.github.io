---
title: "投机解码（Speculative Decoding）：无损加速、EAGLE 与 2026 前沿"
date: 2026-12-23
description: "投机解码（Speculative Decoding）基础八股：Decode 访存瓶颈（Memory-bound）与“先猜后验”流程、单 token 延迟与加速比公式；修正拒绝采样怎么做到分布严格无损及面积守恒直观证明；草稿模型演进（独立小模型、N-gram/Prompt Lookup、Medusa、MTP、Tree Attention 到 EAGLE-1/2/3）；2026 前沿 Causality-Efficiency 困境与 DFlash、DeepSeek-DSpark（半自回归 Markov 偏置 + 置信调度验证）、阶跃 JetSpec（Tree-Causal 并行树 + Forward-KL）；高并发 Compute-bound 退化、KV Cache 回滚与约束解码协同。配三张原理图解、拒绝采样与加速比双交互实验、手撕代码与 10 道高频追问。"
tags: ["llm", "投机解码", "speculative-decoding", "eagle", "推理加速", "面试"]
order: 30
embed: "/reports/interview/speculative-decoding.html"
---
