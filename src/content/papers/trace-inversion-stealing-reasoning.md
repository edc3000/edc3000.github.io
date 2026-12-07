---
title: "Trace Inversion：不露原始 CoT，也能从黑盒答案与摘要反推推理链"
date: 2026-12-07
description: "商业推理模型只返回最终答案和几百字思维摘要，默认这能挡住能力蒸馏。Cornell Tech 这篇工作用弱得多的开源模型（如 R1-Distill-1.5B）先造配对数据、仿造 GPT 风格摘要，再反过来训练一个 7B 逆向模型把 (题目, 摘要, 答案) 还原成数千 token 的详细 CoT。拿它反推 GPT-5.4 mini 后微调 Qwen2.5-7B，JEEBench 从 19.7%（直接蒸馏弱替代模型）升到 31.6%；但方法面向 16k 单轮题、依赖摘要且无质检，搬到长程多轮 Agent 上会撞墙。"
tags: ["llm", "post-training", "distillation", "CoT合成", "逆向推理", "论文精读"]
paperTitle: "How to Steal Reasoning Without Reasoning Traces"
authors: ["Tingwei Zhang", "John X. Morris", "Vitaly Shmatikov"]
venue: "arXiv preprint"
year: 2026
arxivUrl: "https://arxiv.org/abs/2603.07267"
codeUrl: "https://github.com/Tingwei-Zhang/Trace_Inversion_Attack"
verdict: "把原始 CoT 藏起来甚至对内部推理加噪都挡不住能力迁移——只要输出答案正确，攻击者就能用弱替代模型训练逆向还原器，把答案和短摘要重新拉长成可蒸馏的推理监督。"
richReport: "/reports/papers/trace-inversion-stealing-reasoning.html"
---
