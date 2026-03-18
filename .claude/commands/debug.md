---
argument-hint: [description of bug/issue]
description: First-principles debugging for complex issues
---

# Debug Command

## Arguments

$ARGUMENTS - Description of the bug/issue to debug.

## Task

Follow this systematic process. **Evidence over intuition.**

### 1. STOP AND ASSESS

Before touching code, categorize what you know:

- **KNOWN** (verified by logs/tests): List only confirmed facts
- **ASSUMED** (not verified): List everything you think is true but haven't confirmed
- **UNKNOWN** (missing info): List what you don't know but need to

Define the problem precisely:
- **Symptom**: What behavior are we seeing?
- **Expected**: What should happen instead?
- **Delta**: What's the exact difference?

### 2. MAP EXECUTION FLOW

Trace the path: trigger → function chain → error location

```
User action / API call
  → [function 1] in [file]
    → [function 2] in [file]
      → ERROR HERE (or: unexpected result here)
```

### 3. INVESTIGATE UNKNOWNS

Launch investigator agents for each unknown. For each:
- What file(s) to examine
- What specific question to answer
- What code snippets to return as proof

### 4. COLLECT EVIDENCE

- Add logging at entry/exit points of suspect functions
- Check actual values vs expected values
- Verify external dependencies (APIs, DB, env vars)
- Check browser console / network tab if frontend

### 5. FORM AND TEST HYPOTHESIS

Based on evidence:
- **Hypothesis**: "[X] is happening because [Y]"
- **Prediction**: "If hypothesis is correct, then [Z] should be true"
- **Test**: Verify the prediction

### 6. FIX ROOT CAUSE

Only after hypothesis is confirmed:
- Fix the root cause, not the symptom
- Verify the fix resolves the original problem
- Check for side effects

**Key principle**: If you've been going in circles, your assumptions are wrong. Question everything.
