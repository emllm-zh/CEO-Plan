# CEO-Plan

**AI Project Planning + Execution Toolkit** — Plan with premium models, execute with budget models. Save tokens, stay on track.

## Core Philosophy

```
User's Idea
  │
  ▼
CEO-Plan (Premium models: GPT-5, Claude Opus, etc.)
  ├── Understand intent → Scope gate → Lightweight/Full mode
  ├── Output trio: requirements / execution-plan / worker-handoff
  │
  ▼
Worker Skill (Budget models: DeepSeek, GLM, Mimo, etc.)
  ├── Read docs → Reuse check → Write tests → Implement → Verify → Report
  ├── Plan has errors? → Propose fix, wait for confirmation
  │
  ▼
Completion Report → User
```

## Two Skills

| Skill | Purpose | Trigger |
|-------|---------|---------|
| [ceo-planning](ceo-planning/) | Planning — Turn vague ideas into executable documents | `/ceo-plan build a xxx` |
| [worker](worker/) | Execution — Implement the plan task by task | `/worker` |

## Workflow

### 1. Planning Phase (CEO Model)

```text
Tell the CEO model: Follow the ceo-planning process to help me plan a project.
```

Discuss requirements, product direction, and design standards. Output three files:
- `requirements.md` — Requirements document
- `execution-plan.md` — Execution plan
- `worker-handoff.md` — Handoff document

**Small project?** Automatically enters lightweight mode — merges into a single `worker-handoff.md`.

### 2. Execution Phase (Worker Model)

```text
Please read worker-handoff.md, requirements.md, execution-plan.md, and execute strictly according to the plan.
```

The Worker will:
- Implement tasks in order
- Prioritize reusing existing code/libraries
- Write tests → Implement → Verify → Report
- Propose fixes if the plan has errors (won't silently improvise)

## Benefits

- **Save tokens** — Premium models only plan, budget models execute (best for complex/reusable projects)
- **Stay on track** — Detailed plans + clear boundaries constrain the Worker
- **Lightweight mode** — Small projects auto-downgrade to single-document handoff
- **Reuse first** — Worker checks for existing wheels before building new ones
- **Closed-loop feedback** — Worker execution lessons flow back to future planning
- **Bilingual** — Chinese and English support for global users

## File Structure

```text
CEO-Plan/
├── README.md                          ← You are here
├── README-en.md                       ← English version
├── LICENSE                            ← MIT License
│
├── ceo-planning/                      ← CEO Planning Skill
│   ├── SKILL.md                       ← Main: 6 Phases + Lightweight Mode
│   ├── requirements-template.md       ← Requirements template
│   ├── execution-plan-template.md     ← Execution plan template
│   └── worker-handoff-template.md     ← Handoff template
│
├── worker/                            ← Worker Execution Skill
│   ├── SKILL.md                       ← Main: 9 Execution Rules
│   ├── README.md                      ← Worker usage guide
│   ├── templates/
│   │   └── task-execution-template.md ← Task audit log template
│   └── references/
│       ├── ceo-plan-document-handling.md  ← Document parsing guide
│       └── cache-optimization.md          ← Cache optimization guide
│
└── overview.md                        ← Change log
```

## Installation

```bash
# Clone the repository
git clone https://github.com/emllm-zh/CEO-Plan.git

# Copy to your AI platform's skill directory
# Example: copy ceo-planning
cp -r CEO-Plan/ceo-planning ~/.your-platform/skills/

# Example: copy worker
cp -r CEO-Plan/worker ~/.your-platform/skills/
```

## Recommended Opening for Worker AI

**Local coding agent:**
```text
Please read worker-handoff.md, requirements.md, execution-plan.md, and execute strictly according to the plan. Do not expand scope, do not change the tech stack, ask questions if anything is unclear, and submit verification evidence upon completion.
```

**Web chat model:**
```text
Below is the worker-handoff you need to execute. Please read it first and restate your execution boundaries, then wait for me to paste the requirements and execution-plan.
```

## Version History

- **v1.1.0** (2026-06-30) — Added Worker Skill, Lightweight Mode, Feedback Loop, Reuse-First
- **v1.0.0** (2026-06-25) — Initial release, CEO Planning Skill

## Acknowledgments

Based on [obra/superpowers](https://github.com/obra/superpowers)' brainstorming and writing-plans.

Original Author: Jesse Vincent

License: [MIT License](LICENSE)

---

**Premium models think it through, budget models get it done. Save tokens, stay on track.**

[中文版](README.md)
