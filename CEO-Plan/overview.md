# Skill 体系优化总结

## 本次修改一览

共修改 **8 个文件**，解决 **8 个结构性问题**（真实案例由用户自行补充）。

### 1. CEO-Plan SKILL.md（3 处改动）

| 改动 | 解决的问题 |
|---|---|
| Conversation Contract 改为"允许批量提问，但每轮聚焦一个主题" | 经验用户不需要被挤牙膏式提问 |
| Scope Gate 后新增 Lightweight Mode（≤5 task 合并为单文档） | 简单项目不再被迫走完 6 Phase + 3 文档 |
| 末尾新增 Worker Feedback Channel（收集执行反馈用于迭代） | 打通 CEO→Worker 单向流，建立闭环 |

### 2. CEO-Plan README.md

- "节省 token 费用"加了限定条件：仅对频繁复用或复杂项目优势明显
- 新增"支持轻量模式"优势条目

### 3. Worker SKILL.md

- Execution Rules 新增：计划本身有逻辑错误时，Worker 可提出修正建议并等待确认（而非单纯停止）
- 消除了"计划出错死锁"问题

### 4. worker-handoff-template.md

- Execution Protocol 从 9 步重复改为 4 步精简 + 引用 Worker Skill Execution Rules
- 同步加入"计划逻辑错误可提议"条款
- 保留了自包含性，同时消除与 SKILL.md 的重复

### 5. task-execution-template.md

- 文件头新增定位说明：这是审计日志，不是强制执行工具
- 简单任务不需要填满每个字段，完成报告即可

### 6. Worker README.md

- 安装路径从 `~/.hermes/skills/worker/` 改为通用示例 `~/.workbuddy/skills/worker/`

### 7. cache-optimization.md

- 新增 Troubleshooting Low Hit Rate 章节（5 步排查清单，中英双语）

### 8. 前一轮已完成（未改动）

- Worker SKILL.md Rule #3：复用优先（三级检查 + 一次搜索 + 优先知名库）
- task-execution-template.md：Step 2 Reuse Check
- ceo-plan-document-handling.md：checklist + Pitfall #7

## 未解决（用户自行处理）

- **真实案例**：需要一个完整填入的示例项目（如 Todo App 三件套）作为质量基准

## 文件清单

```
CEO-Plan/
  README.md                         ← 已改
  ceo-planning/
    SKILL.md                        ← 已改
    worker-handoff-template.md      ← 已改

Worker-Skill/
  README.md                         ← 已改
  SKILL.md                          ← 已改
  templates/
    task-execution-template.md      ← 已改
  references/
    cache-optimization.md           ← 已改
    ceo-plan-document-handling.md   ← 已改（前一轮）
```
