---
title: "CoT-Factory：不回放环境，给 256k 长程 Agent 轨迹补全可训练 CoT"
date: 2026-12-07
description: "长程 Agent 交互轨迹常缺失 CoT，直接只训动作会让 Qwen3.5-4B 在 Terminal-Bench 2.1 上掉到 3.33%，而前向拒绝采样、Trace Inversion、RLT、VR 全部失效。CoT-Factory 用开源教师沿记录历史做单步分支采样并反转构造 7 万步数据，借 Tree-SFT 压缩 11.51× token 训练 4B 合成模型，再以动作条件 CFG（w=2, T=1.0）和结构化历史核验（拆解 Problem/Plan/Analysis 逐条对账）批量补全，把 Pass@8 拉到 99.84%，跨 8 项指标平均恢复原始 CoT 增益的 68.12%（4B）和 64.24%（9B）。"
tags: ["llm", "post-training", "agent", "CoT合成", "Tree-SFT", "CFG", "论文精读"]
paperTitle: "CoT-Factory: Synthesizing the Missing Reasoning in Agent Trajectories"
authors: ["Tianrui Zhu", "Yong Liu", "Ximan Liu", "Sule Bai", "Shi-Yu Tian", "Yuji Wang", "Jingqi Tian", "Yipeng Sun", "Gu Simiu", "Yansong Tang"]
venue: "arXiv preprint"
year: 2026
arxivUrl: "https://arxiv.org/abs/2611.37703"
verdict: "长程轨迹逆向合成 CoT 成败不在动作似然，而在四件事同时到位：不强求复现原动作的教师分支造题、Tree-SFT 撑起训练规模、Action-CFG 抗长文稀释，以及把 CoT 拆成原子声明对照历史逐条验真。"
richReport: "/reports/papers/cot-factory-agent-reasoning-synthesis.html"
---
