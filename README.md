# Agent PM 新工作范式手册

> 面向 Agent 时代的 AI 产品经理工作手册——以 Agent 平台/中间件 PM 为主视角，兼顾公司内转型 PM 的可读性。

## 这是什么

两本手册，一个目标：帮你从传统 PM 思维切换到 Agent PM 思维。

| 手册 | 阅读方式 | 适合场景 |
|------|---------|---------|
| **流程指南** (process-guide/) | 按阶段顺序阅读 | 正在做产品，需要知道"这个阶段我该做什么、怎么做" |
| **能力模型** (capability-model/) | 按需跳读 | 想系统提升某个能力维度，或准备面试 |

## 流程指南（B）

从发现到迭代，7 个阶段。每个文件回答：**这个阶段 Agent PM 和传统 PM 做法有什么不同？**

| 阶段 | 文件 | 核心问题 |
|------|------|---------|
| 01 发现 | [01-discovery.md](process-guide/01-discovery.md) | 这个问题值不值得用 Agent 解决？ |
| 02 定义 | [02-definition.md](process-guide/02-definition.md) | Agent 应该怎么行为、怎么评判它做得好？ |
| 03 设计 | [03-design.md](process-guide/03-design.md) | 选什么架构？给用户什么样的协作体验？ |
| 04 开发 | [04-development.md](process-guide/04-development.md) | 怎么管理 prompt 质量和行为一致性？ |
| 05 评估 | [05-evaluation.md](process-guide/05-evaluation.md) | 怎么建评估体系，让产品优化有方向？ |
| 06 发布 | [06-launch.md](process-guide/06-launch.md) | 怎么灰度上线，保证安全和合规？ |
| 07 迭代 | [07-iteration.md](process-guide/07-iteration.md) | 怎么让数据飞轮转起来？ |

## 能力模型（A）

5 个 Agent PM 特有的能力维度。每个文件回答：**这个能力为什么重要、怎么分级、怎么提升？**

| 维度 | 文件 | 一句话 |
|------|------|------|
| 01 技术判断力 | [01-tech-judgment.md](capability-model/01-tech-judgment.md) | 不是会写代码，是能做正确的技术取舍 |
| 02 AI Native 设计 | [02-ai-native-design.md](capability-model/02-ai-native-design.md) | 不是在 GUI 上加聊天窗口，是重新思考人机协作 |
| 03 评估体系 | [03-eval-system.md](capability-model/03-eval-system.md) | 你定义什么，产品就优化什么 |
| 04 平台生态 | [04-platform-ecosystem.md](capability-model/04-platform-ecosystem.md) | 从做 feature 到做土壤 |
| 05 商业化 | [05-business-acumen.md](capability-model/05-business-acumen.md) | 成本结构变了，商业模式要重新设计 |

## 模板库

所有模板位于 [templates/](templates/) 目录，可直接复制使用：

| 模板 | 用途 |
|------|------|
| [agent-prd-template.md](templates/agent-prd-template.md) | Agent 产品需求文档 |
| [platform-competitor-matrix.md](templates/platform-competitor-matrix.md) | 竞品能力矩阵 |
| [agent-architecture-decision-template.md](templates/agent-architecture-decision-template.md) | 架构选型决策 |
| [prompt-change-review-checklist.md](templates/prompt-change-review-checklist.md) | Prompt 变更评审 |
| [eval-design-template.md](templates/eval-design-template.md) | 评估体系设计 |
| [agent-launch-checklist.md](templates/agent-launch-checklist.md) | 发布上线检查 |
| [enterprise-security-checklist.md](templates/enterprise-security-checklist.md) | 企业安全上线检查 |
| [ecosystem-health-dashboard.md](templates/ecosystem-health-dashboard.md) | 生态健康度仪表盘 |
| [competitor-tracking-log.md](templates/competitor-tracking-log.md) | 竞品动态追踪日志 |

## 附录

| 文件 | 内容 |
|------|------|
| [glossary.md](appendix/glossary.md) | Agent 领域术语表 |
| [tools-landscape.md](appendix/tools-landscape.md) | 主流工具/平台速查 |
| [competitor-profiles.md](appendix/competitor-profiles.md) | 主流 Agent 平台竞品档案 |

## 如何使用

1. **日常工作卡住了** → 打开对应阶段的流程指南，看方法论 + 模板
2. **准备面试/自我提升** → 打开能力模型，对照分级标准找到短板
3. **需要交付物** → 打开模板库，复制对应模板开始填空

## 核心思维转变

贯穿全手册的四个根本差异：

1. **确定性 → 概率性**：你定义的不是功能规格，是行为边界 + 评估标准
2. **一次交付 → 持续调优**：上线不是终点，模型行为需要持续观察和迭代
3. **单一角色 → 多层协作**：你需要和 prompt engineer、eval 工程师、安全团队紧密配合
4. **用户体验 → 人机协作体验**：用户不仅"用"产品，还要"教"和"纠正" Agent

---

> **维护者注**：本手册面向 Agent 平台/中间件 PM，企业 ToB 场景为主。安全、权限、合规在流程指南和能力模型中均已覆盖。
