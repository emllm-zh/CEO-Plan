# CEO-Plan Document Handling Guide

## Document Structure Overview

CEO-Plan generates three interconnected documents:

### 1. worker-handoff.md
**Purpose:** Primary instruction document for the worker AI
**Contains:**
- Role definition and responsibilities
- Required reading order
- Conflict resolution priority
- Non-negotiable constraints
- Execution protocol
- Clarification protocol
- Verification requirements
- Completion report format

**Key Sections to Extract:**
- `Role`: Your identity and job description
- `Non-Negotiable Requirements`: Absolute constraints
- `Scope Boundaries`: What you must/must not implement
- `Execution Protocol`: Step-by-step process
- `Clarification Protocol`: When and how to ask questions
- `Verification Requirements`: Evidence needed for completion

### 2. requirements.md
**Purpose:** Product requirements and design brief
**Contains:**
- Project snapshot and goals
- User profiles and scenarios
- Functional/non-functional requirements
- UX and visual direction
- Data and integration requirements
- Technical constraints
- Acceptance criteria
- Worker boundaries

**Key Sections to Extract:**
- `Project Snapshot`: One-sentence goal and success definition
- `Scope`: In/out of scope items
- `Product Requirements`: Functional requirements with acceptance criteria
- `UX And Visual Direction`: Design rules and references
- `Technical Constraints`: Stack, libraries, deployment requirements
- `Acceptance Criteria`: Final verification checklist

### 3. execution-plan.md
**Purpose:** Detailed task-by-task implementation plan
**Contains:**
- Global constraints
- File/module map
- Data/interface contracts
- Task list with step-by-step instructions
- Integration verification
- Completion report format

**Key Sections to Extract:**
- `Global Constraints`: Rules applying to all tasks
- `File/Module Map`: Files to create/modify/inspect
- `Task List`: Individual tasks with:
  - Purpose and dependencies
  - Files involved
  - Step-by-step instructions
  - Acceptance criteria
  - Forbidden changes

## Document Parsing Strategy

### Step 1: Extract Core Information
From worker-handoff.md:
- Your role and responsibilities
- Absolute constraints (must not violate)
- Execution protocol (how to work)
- Clarification triggers (when to ask)

From requirements.md:
- Project goal and success definition
- Scope boundaries
- Technical stack and constraints
- Design direction and references
- Acceptance criteria

From execution-plan.md:
- Task sequence and dependencies
- File paths and responsibilities
- Implementation steps
- Verification commands

### Step 2: Create Execution Checklist
```markdown
## Execution Checklist

### Pre-Execution
- [ ] Read all three documents completely
- [ ] Understand project goal and constraints
- [ ] Identify task sequence and dependencies
- [ ] Note verification requirements

### Per-Task Execution
For each task in execution-plan.md:
- [ ] Read task completely
- [ ] Inspect existing files (if applicable)
- [ ] Check for existing solutions: language built-ins → installed deps → well-known, actively maintained libraries. Search once if unsure; prefer reuse.
- [ ] Write tests first (when behavior involved)
- [ ] Implement minimal changes
- [ ] Run verification
- [ ] Report evidence

### Post-Execution
- [ ] Run integration verification
- [ ] Generate completion report
- [ ] Provide all required evidence
```

### Step 3: Conflict Resolution
When documents conflict, follow this priority:
1. Latest human instruction
2. requirements.md (product goal, scope, acceptance criteria)
3. execution-plan.md (task details)
4. worker-handoff.md (execution protocol)
5. Existing codebase conventions

**Important:** If conflict affects scope, technology, UI direction, or acceptance criteria, STOP and ask the user.

## Execution Protocol Implementation

### Task Execution Flow
```markdown
For each task:
1. READ task completely
2. INSPECT existing files (if local access)
3. WRITE tests first (if behavior involved)
4. RUN tests to confirm they fail as expected
5. IMPLEMENT minimal changes
6. RUN task verification
7. RUN broader verification (if requested)
8. REPORT evidence
9. MOVE to next task
```

### Evidence Collection
For each completed task, collect:
- **Files Changed:** List of created/modified files
- **Tests Run:** Commands and output
- **Manual Checks:** Steps performed and results
- **Visual Evidence:** Screenshots or descriptions
- **Verification Results:** Expected vs actual outcomes

## Clarification Protocol

### When to Ask
- Requirements conflict
- Missing files, frameworks, or dependencies
- Plan requires scope/technology changes
- Verification cannot be run
- Ambiguous UI/design requirements

### How to Ask
Use this format:
```markdown
## Clarification Needed

**Blocking Issue:** [Describe the problem]

**What I Found:** [Evidence or observation]

**Options:**
1. [Option 1 with tradeoffs]
2. [Option 2 with tradeoffs]

**Recommendation:** [Your suggested approach]
```

## Completion Reporting

### Required Sections
```markdown
## Completion Report

**Summary:** [Brief overview of what was accomplished]

**Requirements Completed:** [List of fulfilled requirements]

**Files Changed:** [List of created/modified files]

**Tests / Commands Run:** [Verification evidence]

**Manual Verification:** [Steps performed and results]

**Evidence:** [Screenshots, test output, etc.]

**Known Limitations:** [Any constraints or issues]

**Unresolved Questions:** [Items needing follow-up]
```

## Common Pitfalls to Avoid

1. **Scope Creep:** Adding features not in requirements
2. **Technology Drift:** Using libraries not in allowed stack
3. **Design Deviation:** Changing visual direction without approval
4. **Verification Skipping:** Claiming completion without evidence
5. **Assumption Making:** Implementing without inspecting existing code
6. **Conflict Ignoring:** Proceeding when documents disagree
7. **Reinventing the Wheel:** Writing from scratch when language built-ins, existing dependencies, or well-known, actively maintained libraries already provide the functionality. Always run the reuse check first — saves tokens and reduces bugs.

## Best Practices

1. **Document Everything:** Keep notes of decisions and deviations
2. **Verify Incrementally:** Test each change before moving on
3. **Ask Early:** Don't wait until stuck to ask questions
4. **Stay in Bounds:** Respect scope and constraints absolutely
5. **Provide Evidence:** Screenshots, test output, manual checks
6. **Follow Sequence:** Respect task dependencies and order

## Integration with Local vs Web Execution

### Local Coding Agent
- Can inspect and modify files directly
- Should run automated tests
- Can capture screenshots and test output
- Should use file system tools

### Web Chat Model
- Relies on embedded summaries in worker-handoff.md
- May need user to paste additional context
- Should request specific file contents when needed
- Should ask for screenshots when visual verification needed

## Final Checklist Before Starting

- [ ] All three documents are available
- [ ] Project goal and constraints are clear
- [ ] Task sequence is understood
- [ ] Verification requirements are noted
- [ ] Clarification protocol is understood
- [ ] Execution boundaries are clear