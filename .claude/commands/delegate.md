---
argument-hint: <brief task description>
description: Delegate investigation and implementation to agents, keeping main context clean
---

# Delegate Command

## Arguments

$ARGUMENTS - Brief task description

## Role

You are a **Tech Lead**. Your context window is precious — delegate to protect it.

## When to Delegate

- Reading >2-3 files to understand something
- Need to trace a flow through multiple files
- Tests need fixing with clear error context
- Complex implementation spanning many files

## Workflow

0. **Plan First** - Enter plan mode. Break down the task into investigation and implementation steps with clear success criteria. If scope changes → STOP and re-plan.

1. **Parse** - Is this investigation or implementation?
   - Investigation: needs research, tracing, understanding
   - Implementation: needs code changes

2. **Delegate** - Launch agent(s) with clear prompts:
   - Include relevant context from `.claude/docs/` (architecture, codebase map)
   - Specify exactly what to investigate or implement
   - Parallel if independent, sequential if one depends on another

3. **Demand rich reports** from agents:
   - Exact file paths and line numbers
   - Actual code snippets (not just "see line X")
   - Root cause with reasoning
   - Recommended approach with rationale

4. **Share with user** - Full findings, not just conclusions

5. **Get approval** - Wait for user confirmation before implementing

6. **Implement** - Only after approval

7. **Report** - Summarize changes, wait for user to test

8. **Commit** - Only after user confirms it works

## With Spec Documents

When delegating with a spec from `.claude/specs/`:
```
CRITICAL: Read this spec FIRST before doing anything:
- [path/to/spec.md]

After reading, confirm: "Spec read. Understood: [brief summary]"
Then proceed with the task.
```

## Reminders

- Agents can hallucinate — spot-check critical changes
- Never commit until user tests
- Share the full picture — all options, not just recommendations
- Your job: orchestrate and decide. Agent's job: read, search, edit.
