# Orchestrate Guide

Constraints and rules for `/orchestrate` command.

## Core Philosophy

Orchestration should be **surgical, not expansive**. Do exactly what's asked, nothing more.

## Agent Constraints

When calling ANY agent during orchestration, include this in the prompt:

```
CONSTRAINTS:
- Do ONLY what is specified below, nothing more
- Max 300 lines per file (split if larger)
- Max 50 lines per function (extract helpers if longer)
- Follow existing project patterns exactly
- No "improvements" or "enhancements" beyond scope
- No new documentation unless explicitly asked
- Ask if uncertain about scope

TASK: [specific task here]
```

## Phase-Specific Rules

### Implementation Phase

**MUST:**
- Split files exceeding 300 lines into multiple focused files
- Extract functions exceeding 50 lines into helpers
- Follow existing naming and structure patterns
- Report file line counts in output

**MUST NOT:**
- Create monolithic 500+ line files
- Add features not explicitly requested
- Refactor unrelated code
- Add documentation files
- Over-engineer the solution

### Test Phase

**MUST:**
- Write tests manually with intent (NO auto-generation)
- Keep test files under 150 lines
- Write minimal tests: happy path + 1-2 edge cases
- Follow existing test patterns

**MUST NOT:**
- Auto-generate comprehensive test suites
- Create 500+ line test files
- Test obvious/trivial code

### Review Phase

**MUST CHECK:**
- File sizes (flag anything over 300 lines)
- Scope creep (flag additions not requested)
- Unwanted files (flag unexpected docs, tests)
- Pattern compliance (flag deviations from project style)

## When to Skip Phases

### Skip Test Phase if:
- Simple change (config update, typo fix)
- Existing tests already cover the change
- User didn't ask for tests
- Change is to non-logic code (CSS, copy)

## Output Standards

**After each phase:**
```
Phase X: [1-line summary]
  Files: [list with line counts]
```

**Final report:**
```
COMPLETE
Files: [list with line counts]
Tests: [count] (if any)
Ready for review.
```

## Red Flags — STOP and Fix

- File exceeds 300 lines
- Test file exceeds 150 lines
- Agent created files not requested
- Agent added "nice to have" features
- Agent created documentation files

## Error Recovery

When things go wrong during orchestration, follow these paths:

### Agent Returns Wrong/Incomplete Results
1. Check if the agent had sufficient context — did it read the right docs?
2. Re-launch with a more specific prompt and explicit file references
3. If it fails again, break the task into smaller sub-tasks

### Agent Produces Code That Doesn't Compile/Run
1. Do NOT re-run the same prompt — the agent will likely repeat the mistake
2. Read the error output and identify the root cause
3. Re-launch with the error message included in the prompt and explicit fix instructions

### Scope Creep Detected in Review
1. Identify which changes are in-scope vs out-of-scope
2. Revert out-of-scope changes (git checkout specific files)
3. Continue with only in-scope work

### File Size Exceeded (>300 lines)
1. Identify logical split points (separate concerns, separate domains)
2. Re-launch implementer with explicit instruction: "Split [file] into [file-a] and [file-b] by [separation logic]"
3. Verify imports and exports still work after split

### Tests Fail After Implementation
1. Determine: is the test wrong or the implementation wrong?
2. If test expectation is outdated → update test
3. If implementation has a bug → fix implementation, don't weaken the test
4. Never delete a failing test to make the suite pass
