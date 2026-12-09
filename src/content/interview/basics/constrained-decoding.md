---
title: "约束解码与稳定输出 JSON：Logits Mask、FSM/CFG 与工程落地"
date: 2026-12-09
description: "大模型约束解码与稳定输出 JSON 基础八股：如何让大模型稳定输出 JSON 的五层纵深防御体系（Prompt/Schema/Prefill → JSON Mode vs Structured Outputs 约束解码 → SFT/RLVR → 剥离/json_repair/Pydantic 校验 → 带报错回传自愈重试与两阶段抽取）；Logits Mask 原理与解码管线精确顺序（Mask→Temperature→Top-K/Top-P→Softmax）；形式语言表达力谱系（Trie、正则/FSM/DFA、CFG/PDA/Earley）与 JSON Schema 严格子集限制；分词边界错位（跨边界 Token、Token Healing、UTF-8 字节级自动机）；四大工程加速引擎对比（Outlines、SGLang Jump-Forward、XGrammar、llguidance）；推理退化、概率失真与投机解码/Structural Tag 协同。配双交互实验、手撕代码与 14 道高频追问。"
tags: ["llm", "decoding", "constrained-decoding", "json", "xgrammar", "structured-output", "面试"]
order: 25
embed: "/reports/interview/constrained-decoding.html"
---
