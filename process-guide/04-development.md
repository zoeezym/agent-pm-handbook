# 04 开发阶段 — Prompt 工程管理 + 质量内建

> 一句话：Agent PM 在开发阶段的核心工作不是盯进度，而是管理 prompt 质量和行为一致性

## 核心差异

| 传统 PM 开发阶段 | Agent PM 开发阶段 |
|-----------------|-----------------|
| 盯进度、澄清需求、验收功能 | 管理 prompt 版本、评审 prompt 变更、验证行为一致性 |
| 代码 review 是工程团队的事 | Prompt review 是 PM 必须参与的事——它直接影响产品行为 |
| 测试 = 功能测试 | 测试 = 功能测试 + 行为回归测试 + prompt A/B 测试 |

## 方法论：Prompt 即产品规格

**核心认知**：Prompt 不是"调调词"——对于 Agent 产品，prompt 就是产品规格的可执行形式。一个 prompt 的修改等于产品行为的修改。

### Prompt 变更管理三问

每次 prompt 变更前，PM 需要回答：
1. **为什么改 prompt 而不是改模型/工具？** — Prompt 调整是最快的，但不是万能的。有时问题在工具设计或模型能力。
2. **这个变更会影响哪些场景？** — 改了 system prompt 的一个约束，可能影响所有下游行为
3. **怎么验证变更效果？** — 对应的 eval cases 跑过了吗？有没有新增 case 覆盖这次变更？

### Prompt 版本管理

```
每个 Agent 的 prompt 应有三套环境：

开发环境 → 快速迭代，频繁变更
  ↓ （通过 eval 回归 + PM review）
测试环境 → 行为冻结，用于验证
  ↓ （通过灰度 A/B 测试）
生产环境 → 稳定版本，变更需审批
```

### Prompt → Eval Traceability

每个 prompt 版本变更必须关联：
- 修改了什么（diff）
- 为什么改（动机）
- 影响的 eval cases（traceability link）
- Rollback 条件

## PM 在开发阶段的关键动作

1. **定义 prompt 变更的准入门槛**：什么时候改 prompt vs 改模型 vs 改 tool schema？
2. **参与 prompt review**：不是 review 代码，是 review agent 行为——新的 prompt 下 Agent 的行为是否符合预期？
3. **建立行为回归机制**：每次 prompt 变更后，跑一遍核心场景的 eval，确认没有退化
4. **管理三套环境的行为差异**：开发环境的行为 ≠ 测试环境 ≠ 生产环境，PM 需要清楚每个环境的模型/参数/prompt 版本

## 实战示例

> 场景：用户反馈 Agent "太啰嗦"，每次回复前说一大堆

**PM 判断**：这是 prompt 问题还是产品设计问题？

- 先确认：当前 system prompt 是否有"详细解释每一步"的指令？→ 有
- 改 prompt：从"详细解释每一步" → "简洁说明做了什么，只在关键决策点展开"
- 配套 eval：新增一个"回复简洁度"case——验证 Agent 回复 < 200 tokens
- 跑回归：确认改了简洁度后，任务完成率没有下降
- 灰度上线：先给 10% 用户，观察满意度变化

## 配套模板

- [Prompt 变更评审清单](../templates/prompt-change-review-checklist.md)

## 常见坑

1. **把 prompt 完全交给工程团队**：PM 不参与 prompt review——prompt 是产品行为，不是纯技术实现
2. **改了 prompt 不跑回归**：改了一个约束，影响了另一个场景——每次变更必须有 eval 验证
3. **环境间 prompt 不统一**：开发环境 prompt 和线上不一致，开发时验证的"好行为"上线后不存在
