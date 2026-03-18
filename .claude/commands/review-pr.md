---
argument-hint: <PR number, branch name, or "staged">
description: Review code changes for quality, patterns, and issues
---

# Review PR Command

## Arguments

$ARGUMENTS - What to review:
- PR number: `123` — fetches diff from GitHub via `gh pr diff 123`
- Branch name: `feature/auth` — diffs against main/master
- `staged` — reviews currently staged changes
- No args — reviews all uncommitted changes (staged + unstaged)

## Task

### 1. Get the Diff

Based on $ARGUMENTS:
- PR number: `gh pr diff <number>`
- Branch: `git diff main...<branch>`
- Staged: `git diff --cached`
- Default: `git diff HEAD`

### 2. Understand Context

- Read `.claude/docs/CONVENTIONS.md` for project standards
- Read `.claude/docs/ARCHITECTURE_GUIDE.md` for patterns
- Identify which areas of the codebase are affected

### 3. Review Checklist

For each changed file, check:

**Code Quality:**
- [ ] Functions under 50 lines
- [ ] Files under 300 lines
- [ ] Max 4 levels of nesting
- [ ] Max 4 parameters per function
- [ ] No magic numbers — named constants used
- [ ] Self-documenting names

**Patterns & Conventions:**
- [ ] Follows existing project patterns
- [ ] Naming matches conventions
- [ ] File placed in correct directory
- [ ] Import order correct

**Logic & Correctness:**
- [ ] Edge cases handled
- [ ] Error handling present and specific
- [ ] No silent failures (empty catch blocks)
- [ ] Input validation at boundaries
- [ ] No security vulnerabilities (injection, XSS, etc.)

**Scope:**
- [ ] Changes match the stated purpose
- [ ] No unrelated modifications
- [ ] No "while I'm here" improvements
- [ ] No unnecessary new dependencies

**Tests:**
- [ ] New logic has tests
- [ ] Edge cases tested
- [ ] Tests are meaningful (not just coverage padding)

### 4. Categorize Findings

- **MUST FIX** — Bugs, security issues, data loss risks, broken functionality
- **SHOULD FIX** — Convention violations, missing error handling, unclear naming
- **CONSIDER** — Style preferences, minor improvements, optional optimizations
- **GOOD** — Highlight well-written code, smart patterns, good decisions

### 5. Output

```
REVIEW: [PR title or branch name]
Files changed: [count]
Lines: +[added] -[removed]

## Must Fix
- [file:line] — [issue description and why it matters]

## Should Fix
- [file:line] — [issue and recommendation]

## Consider
- [file:line] — [suggestion]

## Good
- [file:line] — [what's done well]

## Summary
[1-2 sentence overall assessment]
Verdict: APPROVE / NEEDS CHANGES / BLOCK
```

### 6. If Reviewing a GitHub PR

After generating the review, ask the user if they want to:
- Post review comments via `gh pr review`
- Just see the analysis locally
