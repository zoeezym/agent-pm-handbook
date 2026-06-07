# Agent 领域术语表

> 本手册中使用的核心术语及定义，保持术语统一

## A-C

| 术语 | 英文 | 定义 |
|------|------|------|
| Agent | AI Agent | 能自主感知环境、规划路径、调用工具、执行任务并迭代调整的 AI 系统 |
| Agent 平台 | Agent Platform | 提供 Agent 构建、编排、工具集成、记忆管理、可观测性等能力的平台产品 |
| A2A | Agent-to-Agent | Agent 间通信协议，用于多 Agent 协作场景 |
| Chain-of-Thought (CoT) | 思维链 | 让模型逐步推理而非直接输出答案的 prompting 技巧 |
| 长期记忆 | Long-term Memory | 跨会话持久化的用户信息和知识，通常用向量库或知识图谱实现 |
| 短期记忆 | Short-term Memory | 当前对话窗口内的上下文管理 |

## D-M

| 术语 | 英文 | 定义 |
|------|------|------|
| DAG | 有向无环图 | Workflow 的常见实现方式，定义确定的执行步骤和分支 |
| DX | Developer Experience | 开发者体验，包括 API 设计、SDK、文档、调试工具等 |
| Eval Rubric | 评估量规 | 定义"好的 Agent 行为"的多维度评分标准 |
| Function Calling | 函数调用 | 模型识别用户意图并调用预定义函数/工具的能力 |
| Human-in-the-Loop (HITL) | 人机回环 | 在 Agent 执行流程中引入人工确认或干预的机制 |
| Hallucination | 幻觉 | 模型生成看似合理但不符合事实的内容 |
| LLM-as-Judge | — | 用一个 LLM 评估另一个 LLM/Agent 的输出质量 |
| MCP | Model Context Protocol | 连接 Agent 与外部工具/数据源的标准化协议 |
| Multi-Agent | 多 Agent 协作 | 多个 Agent 各司其职、协同完成复杂任务 |

## P-Z

| 术语 | 英文 | 定义 |
|------|------|------|
| Plan-and-Execute | 先规划后执行 | Agent 先制定完整计划，再逐步执行 |
| Prompt Injection | 提示注入 | 攻击者通过在输入中嵌入指令改变 Agent 行为的攻击方式 |
| RAG | Retrieval-Augmented Generation | 检索增强生成——从外部知识库检索相关信息再生成回答 |
| ReAct | Reasoning + Acting | 模型交替进行推理和行动，逐步接近目标 |
| Tool Calling | 工具调用 | Agent 调用外部工具/API 获取信息或执行操作 |
| Tracing | 链路追踪 | 记录 Agent 执行过程中每一步的输入、输出、耗时 |
| Workflow | 工作流 | 预定义的多步执行流程，确定性高，路径固定 |
