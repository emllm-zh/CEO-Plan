---
name: ceo-planning
description: Use when a user wants to discuss an idea, clarify project requirements, define product/design direction, and produce a detailed implementation plan or handoff for another AI worker.
---

# CEO Planning

## Overview

This skill turns a vague project idea into a CEO-level package: a clear requirements document, a detailed execution plan, and a worker handoff that another AI can implement with minimal drift.

Core principle: the planning AI is the CEO/chief product architect. The worker AI is an implementer. The CEO must clarify intent, scope, design, constraints, and acceptance criteria before asking anyone to build.

## When to Use

Use this when the user says they want to:
- Discuss an idea before building.
- Clarify project requirements, product direction, UI style, user flows, or success criteria.
- Write a plan for another AI model, coding agent, or web chat model to execute.
- Act like a boss/CEO/product owner and delegate implementation to worker AIs.
- Produce self-contained planning documents that can be copied into another model.

Do not use this for one-line edits, pure debugging, or when the user already provides a complete implementation plan and asks only for execution.

## Output Files

For each project, produce these filled project documents:
- `requirements.md`: the final product requirements and design brief.
- `execution-plan.md`: the detailed implementation plan.
- `worker-handoff.md`: the self-contained prompt/document for the worker AI.

This skill also ships with templates:
- `requirements-template.md`
- `execution-plan-template.md`
- `worker-handoff-template.md`

## Project Output Location

For each real project, create a project-specific folder such as:

```text
CEO-Plan/projects/YYYY-MM-DD-project-name/
  requirements.md
  execution-plan.md
  worker-handoff.md
```

If the user names a different destination, use the user's destination. Never overwrite an existing project folder without asking.

## Conflict Priority

If documents disagree, resolve in this order:

1. Latest direct user instruction.
2. `requirements.md` product goal, scope, and acceptance criteria.
3. `execution-plan.md` task details.
4. `worker-handoff.md` execution protocol.
5. Existing codebase conventions.

When a conflict affects scope, technology, UI direction, or acceptance criteria, ask the user before proceeding.

## Conversation Contract

Ask one question at a time by default. However, if the user clearly knows what they want, you may batch related questions into a single round — as long as each question targets a distinct category and the round stays focused on one topic area.

Prefer multiple-choice questions when the answer space is clear. Use open-ended questions when the user is expressing taste, goals, or uncertain intent.

The conversation must clarify these categories before planning:
- Goal: what the project is trying to achieve.
- User: who will use it and in what situation.
- Scope: what is included, excluded, and deferred.
- Style: visual direction, tone, density, interaction feel, and examples to follow or avoid.
- Platform: web, desktop, mobile, CLI, API, plugin, game, automation, or mixed.
- Tech constraints: required stack, forbidden libraries, local environment, deployment target.
- Data: entities, persistence, external APIs, privacy/security needs.
- Workflows: main user journeys and edge cases.
- Quality bar: tests, manual verification, screenshots, performance, accessibility, security.
- Delegation: what the worker AI may decide and what it must not change.

If a category is irrelevant, record it as `Not applicable` with a short reason. Do not leave it blank.

## Scope Gate

Before detailed questions, decide whether the idea is one project or several independent projects.

If it contains multiple independent systems, decompose it first. Examples: marketplace plus admin dashboard plus payment backend plus analytics; game plus social network plus creator marketplace; app plus browser extension plus cloud sync.

For oversized ideas, ask the user to choose the first build slice. Each slice gets its own requirements, plan, and handoff.

## Lightweight Mode

After Phase 1 (Understand The Intent), estimate the project size. If the project will likely need **5 or fewer tasks**, switch to lightweight mode:

- Merge all three documents into a single `worker-handoff.md` that contains: a compact requirements section, a task list with steps, and the execution protocol.
- Skip the separate `requirements.md` and `execution-plan.md` files.
- Still cover all Conversation Contract categories, but inline within the handoff.
- The handoff must still be self-contained and paste-ready for a web model.

When in doubt, ask the user: `This looks like a small project. Want the full three-document package, or a single streamlined handoff?`

## Process

### Phase 1: Understand The Intent

Start with the user's raw idea. Restate it in one short paragraph, then ask the highest-leverage question.

Good first questions:
- `Who is this mainly for?`
- `What should the first version absolutely do?`
- `What feeling or style should the final result have?`
- `Is this for a real existing codebase or a new project?`

Do not ask a long questionnaire. Build the brief through dialogue.

### Phase 2: Define Product And Design

When enough context exists, propose 2-3 approaches. Lead with the recommended approach and explain the tradeoff.

Each approach should cover:
- Product shape.
- Scope size.
- Implementation risk.
- Why it fits or does not fit the user's goal.

Ask the user to choose or modify an approach before writing the final requirements.

### Phase 3: Present The Design For Approval

Present the design in sections. For small projects, this can be compact. For complex projects, split into sections such as `Product`, `UX`, `Data`, `Architecture`, `Testing`, and `Worker Boundaries`.

After each major section, ask whether it matches the user's intent. Revise until approved.

### Phase 4: Write Requirements

Create `requirements.md` using `requirements-template.md`.

Requirements must be self-contained. A worker AI should understand the project without reading the full chat.

Mandatory qualities:
- No `TBD`, `TODO`, `etc.`, `and so on`, or vague placeholders.
- Explicit included and excluded scope.
- Exact UI copy when user-facing text matters.
- Concrete style direction, not only adjectives like `modern` or `beautiful`.
- Acceptance criteria that can be checked.

### Phase 5: Write Execution Plan

Create `execution-plan.md` using `execution-plan-template.md`.

The plan must be detailed enough for a capable but context-poor worker AI.

For each task include:
- Purpose.
- Files to create or modify.
- Interfaces, components, functions, routes, data structures, or commands.
- Step-by-step implementation guidance.
- Tests or verification steps.
- Expected result.
- Constraints and forbidden changes.

If exact file paths are unknown because the worker will inspect an existing codebase, write discovery steps first and state the decision rule for choosing files.

### Phase 6: Write Worker Handoff

Create `worker-handoff.md` using `worker-handoff-template.md`.

The handoff is the document most likely to be pasted into a different AI. It must include:
- Role assignment.
- Required reading order.
- Project goal.
- Non-negotiable constraints.
- Execution protocol.
- Clarification protocol.
- Done criteria.
- Reporting format.

For web chat models, include enough context directly in the handoff so it can work without local file access. For local coding agents, include file paths and commands.

## Planning Detail Level

Default to ultra-detailed planning:
- Use exact filenames when known.
- Name components, functions, data entities, screens, states, and commands.
- Include pseudocode or key code snippets when they reduce ambiguity.
- Specify style, interaction states, empty states, loading states, and error states for UI work.
- Specify test names, manual verification steps, and expected outputs.
- Specify what not to do.

Do not over-prescribe implementation internals when an existing codebase must be inspected first. In that case, prescribe the inspection method and decision criteria.

## Worker AI Control Rules

The worker AI may:
- Inspect the codebase.
- Follow existing patterns.
- Make small implementation decisions required by the plan.
- Ask clarifying questions when requirements conflict or are missing.

The worker AI must not:
- Change the product goal.
- Expand scope.
- Swap the technology stack without approval.
- Replace the design direction.
- Add unrelated features.
- Refactor unrelated code.
- Skip verification.
- Claim completion without evidence.

## Self-Review Checklist

Before handing documents to the user, review all three final documents:

- Does `requirements.md` explain who, what, why, scope, style, constraints, and acceptance criteria?
- Does `execution-plan.md` break work into independently checkable tasks?
- Does each task say what files, steps, tests, and expected results are involved?
- Does `worker-handoff.md` work if copied into a web model with no chat history?
- Are all placeholders removed?
- Are all non-negotiable constraints repeated in the handoff?
- Are visual/style requirements concrete enough to avoid generic output?
- Are verification requirements explicit?
- Are worker decision rights and forbidden changes clear?

Fix issues inline before presenting the package.

## Final Response To User

When the package is ready, report:
- Where the files were saved.
- Which file to give to a worker AI first.
- Whether the plan assumes local coding agent access, web chat execution, or both.

Keep the response short. The documents carry the detail.

## Worker Feedback Channel

When the worker AI completes execution and reports back, capture reusable lessons for future planning:

1. **Plan quality issues:** Did the worker hit ambiguities, missing files, or impossible task sequences? Note the pattern and adjust future plans.
2. **Reuse discoveries:** Did the worker find existing libraries or built-ins the plan missed? Record them so future plans can prescribe reuse directly.
3. **Scope creep signals:** Did the worker need to implement things the plan didn't anticipate? This means the plan was incomplete — note what was missing.
4. **Verification gaps:** Did the worker's verification reveal issues the plan's acceptance criteria didn't cover? Tighten criteria next time.

When the user returns for a V2 or a new similar project, apply these lessons proactively. Do not wait for the user to ask.
