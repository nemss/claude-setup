---
argument-hint: [instructions] (optional: "exclude X", "only Y", "with message 'Z'")
description: Smart commit with logical grouping
---

# Commit Command

## Arguments

$ARGUMENTS - Optional filtering/customizing instructions.

Supported patterns:
- **Exclusion**: "exclude X", "but not X", "without X"
- **Inclusion**: "only X", "just X"
- **Custom message**: "with message 'X'"
- **Scope**: "frontend only", "backend changes"

## Task

1. **Analyze** - Run `git status` and `git diff --name-only` to see all changes

2. **Categorize** changes by domain:
   - Backend/API, Frontend/UI, Database, Bug Fixes, Config, Features, Documentation

3. **Apply filters** from $ARGUMENTS (exclude/include/scope)

4. **Group logically** - same commit for:
   - Related files implementing a single feature
   - Bug fix + its test
   - Files that depend on each other

   Separate commits for:
   - Bug fixes vs new features
   - Frontend vs backend
   - Database migrations vs app code
   - Unrelated features

5. **Commit** with clear messages:
   ```
   <Type>: <Summary in imperative mood>

   - Key change 1
   - Key change 2
   ```
   Types: `Add`, `Fix`, `Update`, `Remove`, `Refactor`, `Implement`

6. **Stage specific files** - use `git add <files>`, never `git add .`

7. **Report** what was committed and what was skipped
