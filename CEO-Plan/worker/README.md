# Worker Skill 使用指南

配套 `CEO-Plan` 的执行型技能。负责读 `worker-handoff.md`、`requirements.md`、`execution-plan.md`，然后按计划逐任务实施。

## 定位

- **不 redesign** — 按计划执行，不重新设计产品
- **不跳验证** — 每个任务必须提供证据
- **复用优先** — 先检查现有轮子，不重复造
- **计划有错会说** — 提议修正，等确认，不会默默乱改

## 组成

```text
worker/
├── SKILL.md                           ← 主定义：9 条执行规则
├── README.md                          ← 你正在看的
├── templates/
│   └── task-execution-template.md     ← 任务审计日志模板（非强制）
└── references/
    ├── ceo-plan-document-handling.md  ← 文档解析指南
    └── cache-optimization.md          ← 缓存优化指南
```

## 触发方式

以下表达都适合激活 Worker Skill，默认启动指令是 `/worker`：

- `/worker`
- `Please read worker-handoff.md, requirements.md, and execution-plan.md, then execute the plan`
- `根据 worker-handoff.md、requirements.md 和 execution-plan.md 开始工作`
- `按照计划执行`

## 推荐流程

1. 用 `ceo-planning/SKILL.md` 产出 `requirements.md`、`execution-plan.md`、`worker-handoff.md`。
2. 把这三份文档交给 Worker Skill。
3. Worker Skill 按任务执行并提供验证证据。

## 安装

```bash
# 从 CEO-Plan 仓库复制 worker 目录到你的 skill 目录
cp -r CEO-Plan/worker ~/.your-platform/skills/worker/
```

## 执行规则摘要

1. 按顺序读三份文档
2. 改代码前先检查现有文件
3. **复用优先** — 语言内置 → 已装依赖 → 知名活跃库
4. 行为变更先写失败测试
5. 实现最小改动
6. 运行验证
7. 报告证据再进入下一个任务

## 缓存优化

- 稳定规则放在 `SKILL.md` 顶部
- 项目特定信息放在交接文档里
- 保持 section 名称一致
- 预期缓存命中率：60-85%

## 参考文件

- [ceo-plan-document-handling.md](references/ceo-plan-document-handling.md) — 如何解析 CEO-Plan 产出的三份文档
- [cache-optimization.md](references/cache-optimization.md) — 缓存命中率优化与排查
