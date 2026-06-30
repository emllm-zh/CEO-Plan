# Task Execution Template

> **Purpose:** This is an audit trail, not a mandatory execution tool. The worker already has a detailed execution-plan.md — it does not need to fill every field of this template for every task. Use this template when you need to document a complex task, trace a tricky bug, or leave a record for review. For simple tasks, the completion report in the handoff is sufficient.

Use this template to document the execution of each task from the execution plan.

## Task [Number]: [Task Name]

### Task Overview
**Purpose:** [Why this task exists]

**Depends On:** [Previous tasks or "None"]

**Files Involved:**
- Create: [List files to create]
- Modify: [List files to modify]
- Inspect: [List files to inspect first]

### Pre-Execution Checks
- [ ] Read task completely
- [ ] Understand acceptance criteria
- [ ] Identify dependencies
- [ ] Note forbidden changes

### Step-by-Step Execution

#### Step 1: Inspect Existing Files
**Command/Action:**
```bash
# Command to inspect files
```

**Expected Finding:**
- [What you expect to find]

**Actual Finding:**
- [What you actually found]
- [Any differences from plan]

**Action Taken:**
- [ ] Proceed as planned
- [ ] Adjust approach (explain why)

#### Step 2: Reuse Check / 复用检查
**Before writing any new code, answer:**
- [ ] Does the language or standard library already provide this? (e.g. `Array.filter`, `pathlib`, `os.makedirs`)
- [ ] Is it already in the project's installed dependencies? (check `package.json` / `requirements.txt` / `go.mod`)
- [ ] Is there a mature, well-known third-party library? (prefer widely-used, actively maintained ones. If unsure, search once — do not guess)

**Decision:**
- [ ] Reuse existing — no new code needed for this part
- [ ] Use library — will add/import [library name]
- [ ] Must write — no existing solution fits

#### Step 3: Write Tests First (if applicable)
**Test File:** [Path to test file]

**Test Name:** [Test function/method name]

**Required Test Behavior:**
- [What the test should verify]

**Test Code:**
```python
# Test code here
```

**Pre-Implementation Run:**
```bash
# Command to run test
```

**Expected Result:** [Test should fail because...]

**Actual Result:** [What actually happened]

#### Step 4: Implement Changes
**Implementation Plan:**
- [ ] [Step 1 of implementation]
- [ ] [Step 2 of implementation]
- [ ] [Step 3 of implementation]

**Key Code Changes:**
```python
# Code changes here
```

**Constraints Applied:**
- [ ] Checked for existing solutions before writing new code
- [ ] Did not change product goal
- [ ] Did not expand scope
- [ ] Did not change technology stack
- [ ] Followed existing code patterns
- [ ] Did not refactor unrelated code

#### Step 5: Run Verification
**Task-Level Verification:**
```bash
# Command to run task-specific verification
```

**Expected Result:** [What should happen]

**Actual Result:** [What actually happened]

**Broader Verification (if requested):**
```bash
# Command to run broader verification
```

**Expected Result:** [What should happen]

**Actual Result:** [What actually happened]

### Evidence Collection

**Files Changed:**
- [List of created/modified files with brief description]

**Tests Run:**
- [Test commands and output]

**Manual Checks:**
- [Steps performed and results]

**Visual Evidence:**
- [Screenshots or descriptions of UI changes]

**Verification Results:**
- [Expected vs actual outcomes]

### Acceptance Criteria Check
- [ ] [Criterion 1 from task]
- [ ] [Criterion 2 from task]
- [ ] [Criterion 3 from task]

### Forbidden Changes Check
- [ ] Did not [Forbidden change 1]
- [ ] Did not [Forbidden change 2]
- [ ] Did not [Forbidden change 3]

### Issues and Deviations

**Issues Encountered:**
- [Issue 1: Description and resolution]
- [Issue 2: Description and resolution]

**Deviations from Plan:**
- [Deviation 1: Why and impact]
- [Deviation 2: Why and impact]

**Clarifications Needed:**
- [ ] [Question 1]
- [ ] [Question 2]

### Task Completion Status
- [ ] Task completed successfully
- [ ] Task partially completed (explain why)
- [ ] Task blocked (explain why)

### Next Steps
- [ ] Proceed to next task
- [ ] Wait for clarification
- [ ] Re-run verification
- [ ] Adjust implementation

### Notes for Future Tasks
- [Information that might be useful for subsequent tasks]
- [Patterns established in this task]
- [Constraints discovered]

---

## Example Usage

### Task 1: Create Project Structure

**Purpose:** Set up the basic project directory and configuration files

**Depends On:** None

**Files Involved:**
- Create: `package.json`, `tsconfig.json`, `src/index.ts`
- Modify: None
- Inspect: Current directory structure

### Pre-Execution Checks
- [x] Read task completely
- [x] Understand acceptance criteria
- [x] Identify dependencies
- [x] Note forbidden changes

### Step-by-Step Execution

#### Step 1: Inspect Existing Files
**Command/Action:**
```bash
ls -la
```

**Expected Finding:**
- Empty directory or existing project files

**Actual Finding:**
- Directory is empty

**Action Taken:**
- [x] Proceed as planned

#### Step 2: Reuse Check / 复用检查
**Before writing any new code, answer:**
- [x] Language/standard library provides `fs.existsSync`, `fs.writeFileSync` — no new dependency needed
- [x] `vitest` is in the plan's tech stack — will use it for testing
- [x] No additional third-party library required for file creation

**Decision:**
- [x] Reuse existing — language built-ins suffice

#### Step 3: Write Tests First (if applicable)
**Test File:** `tests/structure.test.ts`

**Test Name:** `should have correct project structure`

**Required Test Behavior:**
- Verify that all required files exist
- Verify that package.json has correct structure

**Test Code:**
```typescript
import { existsSync } from 'fs';
import { describe, it, expect } from 'vitest';

describe('Project Structure', () => {
  it('should have required files', () => {
    expect(existsSync('package.json')).toBe(true);
    expect(existsSync('tsconfig.json')).toBe(true);
    expect(existsSync('src/index.ts')).toBe(true);
  });
});
```

**Pre-Implementation Run:**
```bash
npm test
```

**Expected Result:** Test should fail because files don't exist yet

**Actual Result:** Test failed as expected

#### Step 4: Implement Changes
**Implementation Plan:**
- [x] Create package.json with project configuration
- [x] Create tsconfig.json with TypeScript configuration
- [x] Create src/index.ts with basic entry point

**Key Code Changes:**
```json
// package.json
{
  "name": "my-project",
  "version": "1.0.0",
  "scripts": {
    "test": "vitest run"
  }
}
```

**Constraints Applied:**
- [x] Did not change product goal
- [x] Did not expand scope
- [x] Did not change technology stack
- [x] Followed existing code patterns
- [x] Did not refactor unrelated code

#### Step 5: Run Verification
**Task-Level Verification:**
```bash
npm test
```

**Expected Result:** All tests should pass

**Actual Result:** All tests passed

### Evidence Collection

**Files Changed:**
- `package.json` - Project configuration
- `tsconfig.json` - TypeScript configuration
- `src/index.ts` - Entry point file

**Tests Run:**
- `npm test` - All tests passed

**Manual Checks:**
- Verified files exist with `ls -la`
- Checked package.json structure

### Acceptance Criteria Check
- [x] All required files created
- [x] package.json has correct structure
- [x] tsconfig.json has correct configuration

### Task Completion Status
- [x] Task completed successfully

### Next Steps
- [ ] Proceed to Task 2: Set up development environment