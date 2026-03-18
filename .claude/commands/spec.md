---
argument-hint: <description of what to plan>
description: Create implementation plan for complex features, saved to .claude/specs/
---

# Spec Command

## Arguments

$ARGUMENTS - Description of what to plan (e.g., "implement WebSocket notifications", "build user dashboard")

## Task

1. **Analyze & Plan** - Create a comprehensive implementation plan:
   - Break down into 2-4 phases with clear goals
   - Create specific, actionable tasks (developer-sized chunks)
   - Identify dependencies between tasks
   - Note risks and mitigation strategies
   - Reference existing code patterns from `.claude/docs/ARCHITECTURE_GUIDE.md`

2. **Save Spec** - Write to `.claude/specs/<feature-name>-spec.md` using this structure:
   ```markdown
   # Feature: <name>

   ## Overview
   [What and why in 2-3 sentences]

   ## Phases

   ### Phase 1: <name>
   - [ ] Task 1.1 - <description>
   - [ ] Task 1.2 - <description>

   ### Phase 2: <name>
   - [ ] Task 2.1 - <description>

   ## Dependencies
   [What depends on what]

   ## Risks
   [What could go wrong and how to mitigate]

   ## Key Files
   [Which existing files will be modified/created]
   ```

3. **Report Back** - Provide:
   - Spec file location
   - Number of phases and key milestones
   - Immediate next step to begin
