---
argument-hint: [check | update | suggest | topic]
description: Analyze code changes and update documentation
---

# Docs Update Command

## Arguments

$ARGUMENTS - Optional mode:
- Default/no args: Check and update as needed
- `check`: Analysis only, report what needs updating
- `update`: Force comprehensive update
- `suggest`: Suggest improvements without making changes
- Specific topic: Focus on area (e.g., "architecture", "conventions")

## Task

### 1. Analyze Current State

- Check recent git history for changes (`git log --oneline -20`)
- Check CLAUDE.md size (should be under 500 lines)
- Verify all referenced docs in CLAUDE.md exist
- Look for broken references between docs

### 2. Identify Documentation Needs

Check for:
- New patterns used 3+ times that aren't documented
- Architectural changes not reflected in ARCHITECTURE_GUIDE.md
- New files/functions missing from CODEBASE_MAP.md
- Business rules added without updating BUSINESS_LOGIC.md
- Naming/style conventions that evolved but aren't in CONVENTIONS.md

### 3. Execute Based on Mode

**Check mode**: Report what needs updating, don't change anything.

**Update mode**: Make the updates. For each doc:
- ARCHITECTURE_GUIDE.md — update tech stack, structure, patterns
- CODEBASE_MAP.md — add new files, functions, update data flows
- BUSINESS_LOGIC.md — document new rules, formulas
- CONVENTIONS.md — capture new naming/style patterns

**Suggest mode**: List improvement recommendations without changes.

### 4. Quality Checks

Before completing:
- [ ] CLAUDE.md under 500 lines
- [ ] All doc references are valid
- [ ] No contradictions between docs
- [ ] Placeholder sections marked with `<!-- CUSTOMIZE -->`

### 5. Report

```
DOCS STATUS
Files checked: [count]
Updates needed/made: [count]
[Details per file]
```
