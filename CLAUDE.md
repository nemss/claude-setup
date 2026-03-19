# CLAUDE.md - Project Guidelines

<!-- CUSTOMIZE: Replace this section with your project description -->

## Project Overview

**Project Name**: [Your Project Name]
**Description**: [What it does in 1-2 sentences]
**Tech Stack**: [e.g., React 19, Node.js, PostgreSQL]

## Core Principles

### Ask Before Assuming
- When instructions are ambiguous, ask for clarification
- When multiple interpretations are possible, request specifics
- Better to ask than to assume wrong

### Long-Term Solutions Only
- Fix root causes, not symptoms
- Separate concerns properly, don't inline
- Extract shared logic, don't copy-paste
- If someone in 5 years won't understand it, choose the cleaner approach

### Code Structure
- **Functions**: One thing each. Early returns. Pure when possible. Max 50 lines.
- **Files**: One responsibility each. Group by feature, not type. Max 300 lines.
- **Parameters**: Max 4 (use object for more). Max 4 levels of nesting.
- **Errors**: Fail fast with clear messages. Never silently swallow.
- **Validation**: At boundaries only (API inputs, external data). Trust internal code.

## Commands

- `/start [language]` - Load project context (auto-populates docs on first run)
- `/spec <description>` - Create implementation plan, saved to `.claude/specs/`
- `/orchestrate <task>` - Full workflow: analyze, implement, test, review (use for well-defined tasks)
- `/delegate <task>` - Delegate to agents, keeping context clean (use for investigation or multi-step tasks needing user approval at each step)
- `/commit [instructions]` - Smart git commits with logical grouping
- `/debug <issue>` - Systematic first-principles debugging
- `/review-pr <target>` - Review PR, branch, or staged changes
- `/docs-update [check|update|suggest]` - Analyze and update documentation

## Agents

Available in `.claude/agents/` — use via `/orchestrate` and `/delegate`:

| Agent | When to Use |
|-------|-------------|
| `senior-dev-implementer` | Complex features, refactoring, production code |
| `senior-dev-consultant` | Architecture decisions, performance, security review |
| `codebase-analyzer` | Before adding new modules, understanding structure |
| `investigator` | Bug investigation, tracing flows, root cause analysis |
| `strategic-planner` | Start of complex features, multi-phase planning |
| `test-generator` | After implementing features that need tests |
| `docs-explorer` | Library/API lookups, documentation research |
| `docs-maintainer` | After significant changes to keep docs current |
| `task-completion-validator` | Before marking tasks done, final QA check |

## Documentation (consult when needed)

- `.claude/docs/CONVENTIONS.md` - Naming, file organization, testing, styling
- `.claude/docs/ARCHITECTURE_GUIDE.md` - Tech stack, patterns, project structure
- `.claude/docs/CODEBASE_MAP.md` - File locations, key functions, data flows
- `.claude/docs/BUSINESS_LOGIC.md` - Domain rules, formulas, calculations
- `.claude/docs/ENV_SETUP.md` - Environment setup, prerequisites, env vars
- `.claude/docs/TROUBLESHOOTING.md` - Common problems and solutions
- `.claude/docs/ORCHESTRATE_GUIDE.md` - Constraints for `/orchestrate` command
