# Architecture Guide

> Consult this when making architectural decisions, adding new modules, or understanding project structure.

<!-- CUSTOMIZE: Replace all placeholder sections with your project's specifics -->

## Tech Stack

- **Runtime**: [e.g., Node.js 20, Python 3.12, Go 1.22]
- **Framework**: [e.g., Express, Next.js, FastAPI, Gin]
- **Database**: [e.g., PostgreSQL with Prisma, MongoDB, SQLite]
- **Frontend**: [e.g., React 19, Vue 3, Svelte — or N/A]
- **Styling**: [e.g., TailwindCSS v4, CSS Modules — or N/A]
- **Key libraries**: [e.g., TanStack Query, Recharts, date-fns]

## Project Structure

```
src/
├── [directory]/          # [purpose]
├── [directory]/          # [purpose]
└── [entry-point]         # [purpose]
```

<!-- Example for a React project:
src/
├── api/                  # API integration layer
├── components/           # UI components (by feature)
├── hooks/                # Custom React hooks
├── services/             # Pure business logic
├── types/                # TypeScript types
├── constants/            # Shared constants
├── App.tsx               # Root component
└── main.tsx              # Entry point
-->

## Key Patterns

<!-- Document the patterns your project actually uses -->

### [Pattern Name]
- **What**: [description]
- **Where**: [which files/directories]
- **Example**: [brief code example or reference]

## Where to Put New Code

| New Code Type | Location | Notes |
|---------------|----------|-------|
| [type] | [path] | [guidance] |

<!-- Example:
| API integration | src/api/<source>.ts | One file per external API |
| Business logic | src/services/<domain>.ts | Pure functions, no framework deps |
| React hook | src/hooks/use<Name>.ts | Wraps API + business logic |
| UI component | src/components/<feature>/ | Group by feature |
-->

## API / Data Sources

<!-- List external APIs, databases, or data sources -->

| Source | Purpose | Auth | Notes |
|--------|---------|------|-------|
| [name] | [what] | [how] | [rate limits, proxy, etc.] |

## Monorepo Setup

<!-- If this is a monorepo, document the package structure. Remove if single-package. -->

<!-- CUSTOMIZE: Uncomment and fill if using a monorepo

### Package Structure
```
packages/
├── [package-a]/       # [purpose]
├── [package-b]/       # [purpose]
└── shared/            # Shared utilities and types
```

### Package Manager & Workspaces
- **Tool**: [e.g., pnpm workspaces, npm workspaces, yarn workspaces, turborepo, nx]
- **Shared deps**: [how shared dependencies are managed]
- **Build order**: [which packages build first]

### Per-Package Conventions
- Each package MAY have its own `.claude/docs/` for package-specific patterns
- Root `.claude/docs/` contains cross-package conventions
- When working in a package, check for local docs first, then fall back to root

### Cross-Package Rules
- Shared types live in [package/path]
- Internal packages use [versioning strategy: fixed, independent]
- Changes to shared/ require testing all dependent packages
-->

## MCP Servers

<!-- Document MCP server integrations used in this project -->

<!-- CUSTOMIZE: Uncomment and fill if using MCP servers

| Server | Purpose | Config Location |
|--------|---------|-----------------|
| [e.g., GitHub] | [PR management, issues] | `.claude/settings.json` |
| [e.g., PostgreSQL] | [Direct DB queries] | `.claude/settings.json` |

### Setup Instructions
See `.claude/settings.json` for MCP server configuration.
-->
