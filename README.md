# Claude Setup

A reusable template framework for Claude Code-assisted software development. Provides specialized AI agents, workflow commands, and documentation templates that enforce consistent code quality and development practices across any project.

## Quick Start

1. Copy this template into your project root
2. Edit `CLAUDE.md` — fill in your project name, description, and tech stack
3. Run `/start` to auto-detect your codebase and populate documentation
4. Use `/spec`, `/orchestrate`, `/delegate`, and other commands to work

## Project Structure

```
claude-setup/
├── CLAUDE.md                              # Main project guidelines
└── .claude/
    ├── settings.json                      # Permissions and MCP server config
    ├── specs/                             # Feature specs and strategic plans
    ├── agents/                            # 9 specialized AI agents
    │   ├── senior-dev-implementer.md
    │   ├── senior-dev-consultant.md
    │   ├── codebase-analyzer.md
    │   ├── investigator.md
    │   ├── strategic-planner.md
    │   ├── test-generator.md
    │   ├── docs-explorer.md
    │   ├── docs-maintainer.md
    │   └── task-completion-validator.md
    ├── commands/                          # 8 workflow commands
    │   ├── start.md
    │   ├── spec.md
    │   ├── orchestrate.md
    │   ├── delegate.md
    │   ├── commit.md
    │   ├── debug.md
    │   ├── review-pr.md
    │   └── docs-update.md
    └── docs/                              # 7 documentation templates
        ├── CONVENTIONS.md
        ├── ARCHITECTURE_GUIDE.md
        ├── CODEBASE_MAP.md
        ├── BUSINESS_LOGIC.md
        ├── ENV_SETUP.md
        ├── TROUBLESHOOTING.md
        └── ORCHESTRATE_GUIDE.md
```

## Commands

| Command | Description |
|---------|-------------|
| `/start [language]` | Load project context. On first run, auto-detects your codebase and populates documentation templates. |
| `/spec <description>` | Create an implementation plan broken into phases, saved to `.claude/specs/`. |
| `/orchestrate <task>` | Full workflow — analyze, implement, test, and review in one pass. Best for well-defined tasks. |
| `/delegate <task>` | Delegate to agents with user approval at each step. Best for investigation or multi-step tasks. |
| `/commit [instructions]` | Smart git commits with logical grouping by domain. Supports filtering (e.g., "exclude tests", "only frontend"). |
| `/debug <issue>` | First-principles debugging — categorize knowns vs unknowns, trace execution, form and test hypotheses. |
| `/review-pr <target>` | Review a PR, branch, or staged changes. Outputs categorized findings (MUST FIX / SHOULD FIX / CONSIDER). |
| `/docs-update [mode]` | Analyze code changes and update documentation. Modes: `check`, `update`, `suggest`. |

## Agents

Agents are specialized AI roles invoked automatically by `/orchestrate` and `/delegate`.

| Agent | Model | When to Use |
|-------|-------|-------------|
| **senior-dev-implementer** | Sonnet | Complex feature implementations, large refactoring, production-ready code |
| **senior-dev-consultant** | Opus | Architecture reviews, performance optimization, security assessments, debugging |
| **codebase-analyzer** | Sonnet | Understanding project structure, identifying patterns, mapping dependencies |
| **investigator** | Sonnet | Bug investigation, root cause analysis, API/library research, data flow tracing |
| **strategic-planner** | Opus | Complex feature planning, multi-phase projects, architecture overhauls |
| **test-generator** | Sonnet | Focused test suites — max 3-5 tests per feature, no bloat |
| **docs-explorer** | Sonnet | Library/API lookups, understanding external documentation |
| **docs-maintainer** | Sonnet | Keeping project docs current after significant changes |
| **task-completion-validator** | Sonnet | Final validation before marking tasks done (read-only, never modifies code) |

## Documentation Templates

Located in `.claude/docs/`, these are auto-populated by `/start` and kept current by `/docs-update`.

| Document | Purpose |
|----------|---------|
| `CONVENTIONS.md` | Naming conventions, file organization, testing approach, styling, error handling |
| `ARCHITECTURE_GUIDE.md` | Tech stack, project structure, key patterns, where to put new code |
| `CODEBASE_MAP.md` | File locations, key functions, data flows, debugging entry points |
| `BUSINESS_LOGIC.md` | Domain rules, formulas, calculations, process flows, edge cases |
| `ENV_SETUP.md` | Prerequisites, environment variables, setup steps, common setup issues |
| `TROUBLESHOOTING.md` | Common problems and solutions — a living document updated as issues are discovered |
| `ORCHESTRATE_GUIDE.md` | Constraints for the `/orchestrate` command — file size limits, scope rules, red flags |

## Core Principles

These are enforced across all agents and commands:

- **Ask before assuming** — clarify ambiguity, don't guess
- **Long-term solutions only** — fix root causes, not symptoms
- **Functions**: one thing each, max 50 lines, max 4 parameters
- **Files**: one responsibility each, max 300 lines
- **Errors**: fail fast with clear messages, never silently swallow
- **Validation**: at boundaries only (API inputs, external data)

## Customization

To adapt this template for your project:

1. **`CLAUDE.md`** — Fill in project name, description, and tech stack at the top
2. **Run `/start`** — This analyzes your codebase and populates the documentation templates automatically
3. **`.claude/docs/`** — Review and refine the auto-generated docs, especially `BUSINESS_LOGIC.md` which requires domain knowledge
4. **`.claude/settings.json`** — Review default permissions (safe ops allowed, destructive ops denied) and add MCP server integrations as needed
5. **Agents** — The agents work out of the box; customize their prompts in `.claude/agents/` if needed

## License

MIT
