---
title: "Agent 上下文压缩机制：剪枝、Compaction 与缓存博弈"
date: 2026-12-04
description: "多步 Agent 会话中 70%–85% 的 token 来自工具返回与历史思考块，1M 窗口也远不等于有效推理窗口。讲清 L0 源头减负 → L1 外科剪枝（Observation Masking / clear_tool_uses / microcompact）→ L2 结构化增量摘要（Anchored Compaction）→ L3 状态落盘交接与服务端原生压缩的四层漏斗；横向对比截断、掩码、自由摘要、增量账本、LLMLingua/LLMLingua-2 硬压缩、AutoCompressor 软压缩与 KV Cache 淘汰的适用边界；深挖高水位线、锯齿波压缩与 KV Prefix Cache 的成本博弈、Atomic Turn 防 400 红线与存储/视图分离；拆解 Anthropic Context Editing、Claude Code、OpenAI Responses /compact 与 Factory.ai 的工业实现、五大失真模式与探针评测。配锯齿波缓存成本与多轮保真度衰减两个交互实验及高频追问。"
tags: ["llm", "agent", "上下文压缩", "compaction", "kv cache", "上下文工程", "面试"]
order: 28
embed: "/reports/interview/context-compression.html"
---
