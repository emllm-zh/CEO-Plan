# Execution Plan Template

> 用途：把已经确认的需求拆成员工 AI 可以逐项执行的超详细计划。计划要足够自包含，但不能替员工擅自扩大范围。

# [Project Name] Execution Plan

**Goal:**

**Source Requirements:** `requirements.md`

**Worker Target:** Local coding agent and web chat model compatible.

**Output Location:** `CEO-Plan/projects/YYYY-MM-DD-project-name/`

**Planning Assumption:**

**Architecture Summary:

**Tech Stack:**

## Global Constraints

These constraints apply to every task:

- 

## Required Reading Order For Worker

1. `worker-handoff.md`
2. `requirements.md`
3. `execution-plan.md`
4. Existing project files, if this is an existing codebase

## File / Module Map

| Path | Create / Modify / Inspect | Responsibility | Related Tasks |
|---|---|---|---|
|  |  |  |  |

If exact paths are unknown before codebase inspection, define the discovery rule:

- Inspect:
- Choose files by:
- Do not touch:

## Data / Interface Contracts

### Entities

```ts
// Replace or adapt to the project language.
type ExampleEntity = {
  id: string;
};
```

### Public Functions / Components / APIs

| Name | Type | Inputs | Output | Owner Task |
|---|---|---|---|---|
|  |  |  |  |  |

## Task List

### Task 1: [Task Name]

**Purpose:**

**Depends On:** None

**Files:**
- Create:
- Modify:
- Inspect first:

**Worker Instructions:**

- [ ] Step 1: Inspect the relevant existing files.
  - Command or action:
  - Expected finding:

- [ ] Step 2: Write or update the failing test first.
  - Test file:
  - Test name:
  - Required test behavior:
  - If no test framework exists: define the smallest verifiable manual or script-based check first, record the expected failing observation, then implement.

```ts
// Include exact test code, pseudocode, or precise assertions when possible.
```

- [ ] Step 3: Run the targeted test and confirm it fails for the expected reason.
  - Command:
  - Expected result:

- [ ] Step 4: Implement the minimal change.
  - Required structure:
  - Key logic:
  - Constraints:

```ts
// Include key code, pseudocode, or structural sketch when useful.
```

- [ ] Step 5: Run targeted verification.
  - Command:
  - Expected result:

- [ ] Step 6: Run broader verification.
  - Command:
  - Expected result:

- [ ] Step 7: Report evidence.
  - Include changed files:
  - Include tests run:
  - Include screenshots or manual checks if UI is involved:

**Acceptance Criteria:**

- 

**Forbidden Changes:**

- 

**Reviewer Checklist:**

- [ ] Meets the requirement.
- [ ] Does not expand scope.
- [ ] Follows existing code style.
- [ ] Verification evidence is present.

---

### Task 2: [Task Name]

Repeat the full task structure. Do not write `same as above`; each task must stand alone because a worker AI may receive only one task.

## Integration Verification

After all tasks are complete:

- [ ] Run full automated tests:
  - Command:
  - Expected result:

- [ ] Run manual golden path:
  - Steps:
  - Expected result:

- [ ] Check edge cases:
  - Steps:
  - Expected result:

- [ ] Check UI quality if applicable:
  - Desktop viewport:
  - Mobile viewport:
  - Accessibility notes:

## Completion Report Format

The worker AI must report:

```md
## Completion Report

**Summary:**

**Files Changed:**

**Tests / Verification Run:**

**Manual Checks:**

**Screenshots / Evidence:**

**Known Limitations:**

**Questions / Follow-Up:**
```

## Plan Self-Review

Before handing this plan to a worker, confirm:

- [ ] No `TBD`, `TODO`, `etc.`, or vague placeholders remain.
- [ ] Every task has files, steps, verification, and acceptance criteria.
- [ ] Global constraints appear here and in `worker-handoff.md`.
- [ ] UI style and interaction requirements are concrete.
- [ ] The worker knows when to ask questions.
- [ ] The plan is compatible with both local coding agents and copy-paste web chat models.
