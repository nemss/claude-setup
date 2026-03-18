---
argument-hint: [language/framework] (optional, used only on first run)
description: Load project context — auto-populates docs on first run, loads them on subsequent runs
---

# Start Command

## Arguments

$ARGUMENTS - Optional language/framework hint (e.g., "react", "python", "go"). Only used during first-run initialization.

## Task

### Step 1: Detect State

Check if `.claude/docs/ARCHITECTURE_GUIDE.md` still contains placeholder content (`<!-- CUSTOMIZE -->` with no real values filled in, or `[e.g.,` placeholders in Tech Stack).

- **If placeholders** → go to Step 2 (Initialize)
- **If already populated** → go to Step 3 (Load Context)

---

### Step 2: Initialize (first run only)

The docs are empty templates. Analyze the codebase to populate them.

#### 2a. Detect Project Type

Scan for configuration files to determine tech stack:

```
package.json / tsconfig.json  → Node.js / TypeScript
pyproject.toml / setup.py     → Python
go.mod                        → Go
Cargo.toml                    → Rust
pom.xml / build.gradle        → Java
Gemfile                       → Ruby
composer.json                 → PHP
```

Also detect:
- Framework (from dependencies: React, Next.js, FastAPI, Express, etc.)
- Database (from dependencies: prisma, mongoose, sqlalchemy, etc.)
- Test framework (from dependencies or config: jest, vitest, pytest, etc.)
- Styling (tailwind, css modules, styled-components, etc.)
- Package manager (npm, yarn, pnpm, pip, cargo, etc.)

#### 2b. Map Project Structure

- Run directory listing of `src/` or project root
- Identify top-level directories and their purposes
- Count files per directory to understand project size
- Identify entry points (main.*, index.*, app.*)

#### 2c. Detect Patterns

Read 3-5 representative files to identify:
- Naming conventions (camelCase, snake_case, PascalCase)
- File naming patterns (kebab-case.ts, PascalCase.tsx)
- Import style (absolute vs relative, aliases)
- Error handling patterns
- Test file location (co-located vs separate)
- Test naming (*.test.*, *.spec.*)

#### 2d. Populate Documentation

For each doc file, **preserve the template structure** but fill in detected values:

**ARCHITECTURE_GUIDE.md**: Tech Stack, Project Structure, Key Patterns, Where to Put New Code
**CODEBASE_MAP.md**: File Locations, Key Functions, Configuration
**CONVENTIONS.md**: Naming, File Organization, Testing Approach, Import Order
**BUSINESS_LOGIC.md**: Leave mostly as template (requires domain knowledge). Fill Domain Terminology if obvious from code.

#### 2e. Update CLAUDE.md

- Fill in Project Name from package.json/pyproject.toml name field
- Fill in Description from package description
- Fill in Tech Stack summary

#### 2f. Report Initialization

```
INITIALIZED & CONTEXT LOADED

Project: [name]
Stack: [detected stack]
Size: [file count] files across [directory count] directories

Documentation populated:
  ✓ ARCHITECTURE_GUIDE.md - [what was filled]
  ✓ CODEBASE_MAP.md - [what was filled]
  ✓ CONVENTIONS.md - [what was filled]
  △ BUSINESS_LOGIC.md - needs manual input (domain-specific)
  ✓ CLAUDE.md - project overview updated

Manual steps needed:
  - Review and adjust detected conventions
  - Fill in Business Logic (domain rules, formulas)
  - Add API/data source details to Architecture Guide

On-demand docs available:
  - CODEBASE_MAP.md — for navigating unfamiliar code
  - BUSINESS_LOGIC.md — for domain logic and calculations
```

#### Initialization rules

- **Never overwrite** existing non-placeholder content
- If a section already has real content (not `<!-- CUSTOMIZE -->`), skip it
- Prefer accuracy over completeness — leave blank rather than guess wrong
- This is idempotent — safe to run multiple times

Then proceed to Step 3.

---

### Step 3: Load Context

Read the core documentation files:

#### Always Load (core context):

1. `.claude/docs/CONVENTIONS.md` - Code quality, naming, file organization
2. `.claude/docs/ARCHITECTURE_GUIDE.md` - Tech stack, patterns, project structure

#### Load On-Demand (when relevant to your task):

3. `.claude/docs/CODEBASE_MAP.md` - When navigating unfamiliar code, adding new modules, or tracing data flows
4. `.claude/docs/BUSINESS_LOGIC.md` - When working on domain logic, calculations, or business rules

**After reading**, confirm with:
- "Context loaded: [list which files you read]. On-demand docs available: [list which you skipped and when you'd load them]"

**DO NOT proceed with any task until at least the core files are read.**
