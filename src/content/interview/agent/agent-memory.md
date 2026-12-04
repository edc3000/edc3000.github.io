---
title: "Agent Memory：短期记忆与长期记忆"
date: 2026-12-04
description: "LLM 本身无状态，Agent Memory 解决有限上下文预算下的跨轮次与跨会话状态调度。讲为什么 1M+ 长上下文与传统 RAG 不能替代记忆系统，按时间跨度、CoALA 认知三分法（情景、语义、程序）与载体形式的分类体系；短期记忆（工作记忆）的六种上下文工程策略、tool_call/tool_result 完整性与 KV Prefix Cache 权衡；长期记忆的写入抽取（热/冷路径）、巩固与冲突消解（Mem0 四操作与 Zep/Graphiti 双时态图谱）、多模存储、Generative Agents 三维检索打分与遗忘机制；MemGPT/Letta、Mem0、Zep/Graphiti、LangGraph Store/LangMem 与文件式记忆对比；LoCoMo 与 LongMemEval 评测基准、记忆投毒与工程避坑。配短期记忆预算/KV 缓存实验与长期记忆检索打分实验，附高频追问与答题模板。"
tags: ["llm", "agent", "memory", "短期记忆", "长期记忆", "上下文工程", "面试"]
order: 25
embed: "/reports/interview/agent-memory.html"
---
