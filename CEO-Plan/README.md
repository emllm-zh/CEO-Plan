# CEO-Plan

**AI 项目规划 + 执行工具包** — 高级模型规划，平价模型执行，省钱又不跑偏。

## 核心理念

```
用户想法
  │
  ▼
CEO-Plan（高级模型：GPT-5、Claude Opus 等）
  ├── 理解意图 → 拆分范围 → 轻量/完整模式
  ├── 产出三件套：requirements / execution-plan / worker-handoff
  │
  ▼
Worker Skill（平价模型：DeepSeek、GLM、Mimo 等）
  ├── 读三份文档 → 复用检查 → 写测试 → 实现 → 验证 → 报告
  ├── 计划有错？→ 提议修正，等确认
  │
  ▼
完成报告 → 用户
```

## 两大技能

| 技能 | 定位 | 触发词 |
|------|------|--------|
| [ceo-planning](ceo-planning/) | 规划型 — 把模糊想法变成可执行文档 | `/ceo-plan 做一个xxx` |
| [worker](worker/) | 执行型 — 拿着计划逐任务实施 | `/worker` |

## 使用流程

### 1. 规划阶段（CEO 模型）

```text
对 CEO 模型说：按照 ceo-planning 的流程，帮我规划一个项目。
```

与 CEO 模型商讨需求、产品方向、设计标准，产出三个文件：
- `requirements.md` — 需求文档
- `execution-plan.md` — 执行计划
- `worker-handoff.md` — 交接文档

**小项目？** 自动进入轻量模式，合并为单个 `worker-handoff.md`。

### 2. 执行阶段（Worker 模型）

```text
请阅读 worker-handoff.md、requirements.md、execution-plan.md，严格按计划执行。
```

Worker 会：
- 按任务顺序实施
- 优先复用现有代码/库
- 写测试 → 实现 → 验证 → 报告
- 遇到计划错误会提议修正，不会默默乱改

## 优势

- **省钱** — 高级模型只规划，平价模型执行（对复杂/复用项目优势最明显）
- **不跑偏** — 详细计划 + 明确边界约束 Worker
- **轻量模式** — 小项目自动降级为单文档交接
- **复用优先** — Worker 会先检查现有轮子，不重复造
- **闭环反馈** — Worker 的执行教训会回流到下次规划
- **中英双语** — 适合国内外用户

## 文件结构

```text
CEO-Plan/
├── README.md                          ← 你正在看的
├── README-en.md                       ← 英文版
├── LICENSE                            ← MIT License
│
├── ceo-planning/                      ← CEO 规划技能
│   ├── SKILL.md                       ← 主定义：6 Phase + 轻量模式
│   ├── requirements-template.md       ← 需求文档模板
│   ├── execution-plan-template.md     ← 执行计划模板
│   └── worker-handoff-template.md     ← 交接文档模板
│
├── worker/                            ← Worker 执行技能
│   ├── SKILL.md                       ← 主定义：9 条执行规则
│   ├── README.md                      ← Worker 使用指南
│   ├── templates/
│   │   └── task-execution-template.md ← 任务审计日志模板
│   └── references/
│       ├── ceo-plan-document-handling.md  ← 文档解析指南
│       └── cache-optimization.md          ← 缓存优化指南
│
└── overview.md                        ← 改动记录
```

## 安装

```bash
# 克隆仓库
git clone https://github.com/emllm-zh/CEO-Plan.git

# 复制到你的 AI 平台的 skill 目录
# 示例：复制 ceo-planning
cp -r CEO-Plan/ceo-planning ~/.your-platform/skills/

# 示例：复制 worker
cp -r CEO-Plan/worker ~/.your-platform/skills/
```

## 给 Worker AI 的推荐开场

**本地编程代理：**
```text
请阅读 worker-handoff.md、requirements.md、execution-plan.md，严格按计划执行。
不要扩大范围，不要换技术栈，遇到不明确内容先提问，完成后按要求提交验证证据。
```

**网页聊天大模型：**
```text
下面是你要执行的 worker-handoff。请先阅读并复述你的执行边界，
再等待我继续粘贴 requirements 和 execution-plan。
```

## 版本历史

- **v1.1.0** (2026-06-30) — 新增 Worker Skill、轻量模式、反馈闭环、复用优先
- **v1.0.0** (2026-06-25) — 初始版本，CEO 规划技能

## 致谢

基于 [obra/superpowers](https://github.com/obra/superpowers) 的 brainstorming 和 writing-plans 优化。

原作者：Jesse Vincent

许可证：[MIT License](LICENSE)

---

**高级模型想清楚，平价模型动手干。省 token，不跑偏。**

[English Version](README-en.md)
