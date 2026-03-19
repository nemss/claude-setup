# Project Conventions

> Project-specific naming, organization, testing, and styling conventions.

<!-- CUSTOMIZE: Fill in the conventions your project follows -->

## Naming Conventions

```
Functions: verb + noun      → getUserById, calculateTotal
Booleans: is/has/should    → isActive, hasPermission
Constants: UPPER_SNAKE     → MAX_RETRIES, DEFAULT_TIMEOUT
Classes: PascalCase        → UserService, AuthMiddleware
```

<!-- Add project-specific naming:
Files: [convention]        → [example]
Components: [convention]   → [example]
Hooks: [convention]        → [example]
-->

## File Organization

### Directory Structure
```
src/
├── [your actual structure here]
```

### File Naming
| Type | Convention | Example |
|------|------------|---------|
| [type] | [pattern] | [example] |

<!-- Example:
| Services | camelCase.ts | `buySignal.ts` |
| Components | PascalCase.tsx | `BuySignalGauge.tsx` |
| Hooks | use*.ts | `useBuySignal.ts` |
| Types | index.ts in types/ | `types/index.ts` |
-->

## Import Order

```typescript
// 1. External packages
import { something } from 'external-lib';

// 2. Internal absolute imports
import { util } from '@/utils';

// 3. Relative imports
import { helper } from './helper';
```

## Testing Approach

<!-- Document your testing conventions -->

- **Framework**: [e.g., Vitest, Jest, Playwright]
- **Location**: [e.g., co-located, separate __tests__/]
- **Naming**: [e.g., *.test.ts, *.spec.ts]

### What to Test
- Business logic (services, calculations)
- Edge cases (null, empty, boundary values)
- Error paths

### What NOT to Test
- Trivial code (getters, simple mappings)
- Implementation details
- Third-party library behavior

## UI / Styling Conventions

<!-- Fill in if this is a frontend project, remove if not -->

### Framework
- **CSS approach**: [e.g., TailwindCSS v4, CSS Modules, styled-components]

### Design Tokens
<!-- List your custom CSS variables, colors, spacing, etc. -->

### Component Patterns
<!-- Document reusable component patterns -->

## Git Workflow

<!-- CUSTOMIZE: Adjust to match your team's workflow -->

### Branch Naming
```
feature/<short-description>    → feature/user-auth
fix/<short-description>        → fix/login-redirect
refactor/<short-description>   → refactor/api-client
```

### Pull Requests
- Keep PRs under 400 lines of changes when possible
- One logical change per PR
- Require at least 1 review before merge
- Squash merge to keep history clean

### Merge Strategy
- `main` is always deployable
- Feature branches merge into `main` via squash merge
- Delete branches after merge

## API Response Format

<!-- CUSTOMIZE: Define your API response envelope -->

```json
// Success
{
  "data": { ... },
  "meta": { "page": 1, "total": 42 }
}

// Error
{
  "error": {
    "code": "NOT_FOUND",
    "message": "User not found"
  }
}
```

### HTTP Status Codes
| Code | When |
|------|------|
| 200 | Success |
| 201 | Created |
| 400 | Validation error |
| 401 | Not authenticated |
| 403 | Not authorized |
| 404 | Not found |
| 500 | Server error |

## Error Handling

```typescript
// DO: Specific, informative errors
throw new Error(`User ${userId} not found in database`);

// DON'T: Swallow or generic
catch (e) { return null; }
catch (e) { throw new Error('Error'); }
```

- Validate at boundaries (API inputs, external data)
- Fail fast with clear messages
- Trust internal code — don't re-validate between modules

## Anti-Patterns (Never Do)

| Anti-Pattern | Instead |
|--------------|---------|
| God objects/files | Split by responsibility |
| Deep nesting (>4) | Early returns, extract functions |
| Magic numbers | Named constants |
| Silent failures | Throw or log errors |
| Copy-paste code | Extract shared function |
