# CEO-Plan

AI Project Planning Toolkit - Plan with Premium Models, Execute with Budget Models

## Core Philosophy

- CEO models (GPT5.5, opus 4.8) handle thinking and planning
- Worker models (GLM5.2, DeepSeekV4-pro, MimoV2.5-pro) handle strict execution
- Premium models are expensive - use them only for planning
- Budget models are cheap - use them for executing detailed plans
- Detailed plans prevent worker models from going off-track

## Usage

1. Tell the CEO model: `/ceo-plan build a xxx`
2. Discuss requirements, product direction, and design standards with the CEO model
3. Generate three files: `worker-handoff.md`, `execution-plan.md`, `requirements.md`
4. Switch to the worker model
5. Tell the worker model: Follow `worker-handoff.md` and `execution-plan.md`, don't go off-track, ask me if anything is unclear

## Benefits

- Save token costs (premium models plan, budget models execute)
- Ensure quality (detailed plans constrain worker models)
- Reduce rework (think thoroughly before building)
- Clear boundaries prevent worker models from drifting
- Bilingual support for global users

## File Structure

```text
ceo-planning/
  SKILL.md                      # CEO planning assistant skill definition
  requirements-template.md      # Requirements document template
  execution-plan-template.md    # Execution plan template
  worker-handoff-template.md    # Worker AI handoff template
```

## Recommended Workflow

1. Tell the CEO planning assistant:

```text
Follow the ceo-planning process to help me plan a project.
```

2. Chat with the CEO planning assistant to clarify goals, requirements, style, features, boundaries, and acceptance criteria.

3. The CEO planning assistant generates three project-specific documents:

```text
requirements.md
execution-plan.md
worker-handoff.md
```

4. Give `worker-handoff.md` to the worker AI. For complex projects, also provide `requirements.md` and `execution-plan.md`.

## Recommended Opening for Worker AI

Local coding agent:

```text
Please read worker-handoff.md, requirements.md, execution-plan.md, and execute strictly according to the plan. Do not expand scope, do not change the tech stack, ask questions if anything is unclear, and submit verification evidence upon completion.
```

Web chat model:

```text
Below is the worker-handoff you need to execute. Please read it first and restate your execution boundaries, then wait for me to paste the requirements and execution-plan.
```

## Acknowledgments

Based on [obra/superpowers](https://github.com/obra/superpowers)' brainstorming and writing-plans, optimized to save your token costs for a win-win. Even Lü Bu needs a Red Hare to perform his best.

Original Author: Jesse Vincent

License: MIT License

---

**Save your token costs, achieve a win-win. Even Lü Bu needs a Red Hare to perform his best.**

[中文版](README.md)
