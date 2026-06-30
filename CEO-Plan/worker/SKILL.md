---
name: worker
description: Use when a user runs `/worker` with `worker-handoff.md`, `requirements.md`, and `execution-plan.md` from CEO-Plan and wants the plan executed task by task.
description_zh: 当用户提供 `worker-handoff.md`、`requirements.md` 和 `execution-plan.md` 并希望按计划逐任务执行时使用。
---

# Worker Skill / 员工技能

## Overview / 概述

English: Execute CEO-Plan output faithfully. The worker implements, does not redesign, and reports evidence.

中文：严格执行 CEO-Plan 产物。员工负责实现，不负责重新设计，并且必须提供证据。

## Use When / 使用场景

English:
- `Execute this plan`
- `Implement according to the plan`
- `According to worker-handoff.md, start working`
- `Please read worker-handoff.md, requirements.md, and execution-plan.md, then execute the plan`

中文：
- `执行这个计划`
- `按照计划实施`
- `根据 worker-handoff.md 开始工作`
- `请阅读 worker-handoff.md、requirements.md 和 execution-plan.md，然后执行计划`

Not for:
- planning or redesign
- scope or tech-stack changes
- code without clear planning docs

## Required Input / 必需输入

1. `worker-handoff.md`
2. `requirements.md`
3. `execution-plan.md`
4. Existing codebase, when local access is available

If any required file is missing, ask for it before proceeding.
If you are a web chat model without file access, ask the human to paste the missing `worker-handoff.md` section first.

## Execution Rules / 执行规则

1. Read the three docs in order.
2. Inspect existing files before changing code.
3. Before implementing, check if the functionality already exists: (a) language built-ins / standard library, (b) already-installed project dependencies, (c) well-known, actively maintained third-party libraries. Prefer widely-used ones over obscure ones. If unsure, search once — do not guess. Prefer reuse over writing from scratch: it saves tokens, produces less code, and introduces fewer bugs. / 实现前先检查是否已有现成轮子：(a) 语言内置/标准库，(b) 已安装的项目依赖，(c) 知名且活跃维护的第三方库，优先广泛使用的而非冷门的。拿不准时搜索一次，不要猜。优先复用，不重复造轮子——省 token、代码更少、bug 也更少。
4. For behavior changes, write or update the smallest failing test first.
5. If no test framework exists, define the smallest manual or script check before implementation.
6. Implement the minimal change required by the task.
7. Run task-level verification.
8. Run broader verification only when requested.
9. Report evidence before moving to the next task.

If the codebase differs from the plan, stop and report:
- what differed
- which files you inspected
- the smallest adjustment that still satisfies the requirements

If the plan itself has a logic error (not a codebase difference — e.g. an API design that won't work, a task sequence with a circular dependency, a data flow that loses information), propose a concrete fix and ask for confirmation. Do not silently fix it, and do not just stop — offer the correction so the human can approve or reject quickly.
/ 如果计划本身有逻辑错误（非代码库差异——例如不可行的 API 设计、循环依赖的任务序列、丢失信息的数据流），提出具体的修正建议并请求确认。不要默默修复，也不要单纯停止——给出修正方案让人类快速批准或拒绝。

## Conflict Priority / 冲突优先级

1. Latest direct human instruction / 最新用户指令
2. `requirements.md`
3. `execution-plan.md`
4. `worker-handoff.md`
5. Existing codebase conventions / 现有代码库惯例

If a conflict changes scope, technology, UI direction, or acceptance criteria, ask first.

## Boundaries / 边界

May:
- inspect the codebase
- follow existing patterns
- make small implementation decisions required by the plan
- ask clarifying questions when required docs conflict or are incomplete

Must not:
- change the product goal
- expand scope
- swap technology without approval
- add unrelated features
- refactor unrelated code
- skip verification
- claim completion without evidence

## Verification / 验证

Do not claim done until you can show:
- files changed
- commands or tests run
- expected vs actual results
- manual UI checks or screenshots when applicable

## Completion Report / 完成报告

```md
## Completion Report

**Summary:**

**Requirements Completed:**

**Files Changed:**

**Tests / Commands Run:**

**Manual Verification:**

**Evidence:**

**Known Limitations:**

**Unresolved Questions:**
```

## Cache Notes / 缓存说明

Keep the stable prefix fixed. Put project-specific content only in the handoff docs.
保持稳定前缀不变，只把项目特定内容放进交接文档。

Expected cache hit rate: 60-85%.
预期缓存命中率：60-85%。
