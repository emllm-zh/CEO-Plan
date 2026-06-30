# Release Notes

## v1.1.0 (2026-06-30)

### 新增 Worker Skill

完整的执行型技能，配套 CEO-Plan 使用：

- **9 条执行规则** — 按顺序读文档 → 复用检查 → 写测试 → 实现 → 验证 → 报告
- **复用优先** — 三级检查：语言内置 → 已装依赖 → 知名活跃库，搜索一次不要猜
- **计划错误处理** — 遇到计划逻辑错误时，提出修正建议并等待确认，不会默默乱改
- **缓存优化** — 稳定前缀 + 一致标题，目标命中率 60-85%
- **文档解析指南** — 如何高效读取和使用 CEO-Plan 产出的三份文档

### CEO-Plan 新特性

- **轻量模式** — ≤5 个任务的小项目自动合并为单个 `worker-handoff.md`，跳过完整三文档流程
- **Worker Feedback Channel** — 收集 4 类执行反馈（计划质量/复用发现/范围蔓延/验证缺口），下次规划主动应用
- **批量提问** — 经验用户可批量提问，每轮聚焦一个主题

### 改动统计

| 维度 | 数量 |
|------|------|
| 修改文件 | 8 个 |
| 新增规则 | 3 条 |
| 新增章节 | 4 个 |

### 文件变更

**CEO-Plan:**
- `ceo-planning/SKILL.md` — 新增 Lightweight Mode、Worker Feedback Channel、批量提问
- `ceo-planning/worker-handoff-template.md` — Execution Protocol 精简为 4 步 + 计划错误可提议条款
- `README.md` — 更新优势描述，新增轻量模式说明

**Worker Skill (新增):**
- `worker/SKILL.md` — 9 条执行规则 + 复用优先 + 计划错误处理
- `worker/README.md` — 使用指南
- `worker/templates/task-execution-template.md` — 任务审计日志模板
- `worker/references/ceo-plan-document-handling.md` — 文档解析指南
- `worker/references/cache-optimization.md` — 缓存优化 + 排查指南

---

## v1.0.0 (2026-06-25)

### 初始版本

- CEO 规划技能（ceo-planning）
- 6 Phase 流程：理解意图 → 范围拆分 → 需求文档 → 执行计划 → 交接文档 → 自检
- 三份模板：requirements-template / execution-plan-template / worker-handoff-template
- 中英双语支持
