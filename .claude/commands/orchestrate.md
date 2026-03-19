---
argument-hint: <task description>
description: Full workflow - analyze, implement, test, review
---

# Orchestrate Command

## Instructions

Read `.claude/docs/ORCHESTRATE_GUIDE.md` for constraints and phase-specific rules.

## Arguments

$ARGUMENTS - Task description (e.g., "add user notifications", "refactor auth module")

## Task

Execute focused workflow with constraints from the guide:

0. **Plan First** - Enter plan mode. Define execution steps and verification criteria before starting. If something breaks mid-workflow → STOP and re-plan.

1. **Understand** - Launch an agent to analyze codebase patterns relevant to the task. Have it read `.claude/docs/ARCHITECTURE_GUIDE.md` and `.claude/docs/CODEBASE_MAP.md` first.

2. **Implement** - Launch an agent to write production code. Include the CONSTRAINTS block from the guide in the prompt. Provide architecture context and patterns to follow.

3. **Test** - Generate tests if the change involves business logic. Skip for simple changes (CSS, config, typo). Keep to 3-5 tests max, 150 lines max.

4. **Review** - Launch an agent to check for red flags: files over 300 lines, scope creep, pattern deviations, unwanted files.

Key principles:
- Include CONSTRAINTS block from guide in every agent prompt
- Verify file line counts after implementation (max 300)
- Stop on red flags, fix before proceeding
- No commits until user approves
