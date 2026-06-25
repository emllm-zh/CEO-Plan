# CEO-Plan

AI项目规划工具包 - 用高级模型规划，用平价模型执行

## 核心理念

- CEO模型（GPT5.5、opus 4.8）负责想清楚、写计划
- 员工模型（GLM5.2、DeepSeekV4-pro、MimoV2.5-pro）负责严格执行
- 高级模型token贵，只用来规划；平价模型便宜，用来执行详细计划
- 先有超级详细的计划书，员工模型才不会跑偏

## 使用方法

1. 对CEO模型说：`/ceo-plan 做一个xxx`
2. 与CEO模型商讨需求、产品方向、设计标准
3. 产出三个文件：`worker-handoff.md`、`execution-plan.md`、`requirements.md`
4. 切换到员工模型
5. 告诉员工模型：根据`worker-handoff.md`和`execution-plan.md`开始工作，不要越界，不懂不明白一定要来问我

## 优势

- 节省token费用（高级模型只规划，平价模型执行）
- 保证质量（详细计划约束员工模型）
- 减少返工（先想清楚再动手）
- 员工模型有明确边界，不会跑偏
- 中英文双语支持，适合国内外用户

## 文件说明

```text
ceo-planning/
  SKILL.md                      # CEO规划助手的技能定义
  requirements-template.md      # 需求文档模板
  execution-plan-template.md    # 执行计划模板
  worker-handoff-template.md    # 员工AI交接模板
```

## 推荐流程

1. 你对 CEO 规划助手说：

```text
按照 ceo-planning 的流程，帮我规划一个项目。
```

2. 你和 CEO 规划助手聊天，把目标、需求、样式、功能、边界和验收标准聊清楚。

3. CEO 规划助手根据模板产出某个具体项目的三个成品文件：

```text
requirements.md
execution-plan.md
worker-handoff.md
```

4. 你把 `worker-handoff.md` 交给员工 AI。复杂项目再同时交给它 `requirements.md` 和 `execution-plan.md`。

## 给员工 AI 的推荐开场

本地编程代理：

```text
请阅读 worker-handoff.md、requirements.md、execution-plan.md，严格按计划执行。不要扩大范围，不要换技术栈，遇到不明确内容先提问，完成后按要求提交验证证据。
```

网页聊天大模型：

```text
下面是你要执行的 worker-handoff。请先阅读并复述你的执行边界，再等待我继续粘贴 requirements 和 execution-plan。
```

## 致谢

基于 [obra/superpowers](https://github.com/obra/superpowers) 的 brainstorming 和 writing-plans 优化。

原作者：Jesse Vincent

许可证：MIT License

---

**节省你的token资费，实现双赢，吕布也要配合一匹赤兔马。**

[English Version](README-en.md)
