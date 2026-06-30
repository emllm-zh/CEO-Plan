# Worker Skill 使用指南

这是配套 `CEO-Plan` 产物的执行型 skill。它负责读 `worker-handoff.md`、`requirements.md`、`execution-plan.md`，然后按计划逐任务实施。

## 组成

- `SKILL.md`：worker 行为的主定义，也是缓存优化的核心文件。
- `references/`：补充说明与优化原则。
- `templates/`：任务执行模板。
- `CEO-Plan/`：与本 skill 配套的规划侧技能与模板。

## 推荐流程

1. 用 `CEO-Plan/ceo-planning/SKILL.md` 产出 `requirements.md`、`execution-plan.md`、`worker-handoff.md`。
2. 把这三份文档交给 Worker skill。
3. Worker skill 按任务执行并提供验证证据。

## 触发方式

以下表达都适合激活 Worker skill，默认启动指令是 `/worker`：

- `/worker`
- `Please read worker-handoff.md, requirements.md, and execution-plan.md, then execute the plan`
- `根据 worker-handoff.md、requirements.md 和 execution-plan.md 开始工作`
- `按照计划执行`

## 安装

将整个 `Worker-Skill` 文件夹复制到你的 skill 目录（具体路径取决于你使用的 AI 平台）：

```bash
# 示例：复制到用户级 skill 目录
cp -r Worker-Skill ~/.workbuddy/skills/worker/
```

## 优化原则

- 让稳定规则留在 `SKILL.md` 顶部。
- 把项目特定信息留在交接文档里。
- 让 `worker-handoff.md` 尽量自包含，方便网页模型直接执行。
- 保持同一组 section 名称，减少缓存抖动。
- 统一缓存预期：60-85%。

## 参考文件

- `SKILL.md`
- `references/ceo-plan-document-handling.md`
- `references/cache-optimization.md`
- `templates/task-execution-template.md`
