---
name: skill-refactor-clean
description: Safely identify and remove dead code with test verification before each deletion. User-triggered only.
disable-model-invocation: true
---

# Refactor Clean - Dead Code Removal

Safely identify and remove dead code with test verification before each deletion.

## When to Use

Use this command when:
- Codebase has accumulated unused code
- After major refactoring to clean up remnants
- Before major releases to reduce bundle size
- Code review identified dead code

## Dead Code Detection Process

### 1. Run Analysis Tools

**TypeScript/Angular:**
```bash
# Find unused exports
npx ts-prune

# Find unused dependencies
npx depcheck

# Find unused files (if available)
npx knip
```

**Python/Django:**
```bash
# Find unused imports
autoflake --check --remove-all-unused-imports -r backend/

# Find unused variables
pylint backend/ --disable=all --enable=unused-variable,unused-import
```

### 2. Categorize Findings

Group by risk level:

| Risk | Examples | Action |
|------|----------|--------|
| **SAFE** | Test utilities, unused test helpers | Can delete after verification |
| **CAUTION** | Unused components, API endpoints | Verify not used dynamically |
| **DANGER** | Config files, entry points, exports | Do NOT delete without deep analysis |

### 3. Verification Before Deletion

For EACH item to delete:

1. **Search for dynamic usage**
   ```bash
   # Check for string references
   rg "ComponentName" --type ts
   rg "function_name" --type py
   ```

2. **Run full test suite**
   ```bash
   # Frontend
   npm test
   
   # Backend
   docker compose run --rm backend python manage.py test
   ```

3. **Verify tests pass** before proceeding

4. **Delete the code**

5. **Re-run tests** to confirm no regressions

6. **Rollback immediately** if tests fail

### 4. Safe Deletion Checklist

Before deleting any code:

- [ ] Searched for string references (dynamic imports, lazy loading)
- [ ] Searched for reflection/metaprogramming usage
- [ ] Checked if exported in public API
- [ ] Verified not used in configuration files
- [ ] Confirmed tests pass before deletion
- [ ] Confirmed tests pass after deletion

## What NOT to Delete

**Never delete without explicit user confirmation:**
- Entry point files (`main.ts`, `manage.py`, `app.module.ts`)
- Configuration files (`*.config.ts`, `settings.py`)
- Public API exports
- Migration files
- Fixture/seed data files
- CI/CD scripts

## Report Format

```markdown
## Dead Code Analysis Report

### Safe to Remove (Verified)
| File | Item | Reason | Tests |
|------|------|--------|-------|
| `utils.ts` | `unusedHelper()` | No references found | Pass |
| `old-component.ts` | Entire file | Replaced by new-component | Pass |

### Requires Review (Caution)
| File | Item | Concern |
|------|------|---------|
| `api.service.ts` | `legacyEndpoint()` | May be used by external clients |

### Do Not Remove (Danger)
| File | Item | Reason |
|------|------|--------|
| `app.config.ts` | `featureFlag` | Configuration file |

### Summary
- **Safe deletions:** X items
- **Lines removed:** Y
- **Bundle size reduction:** Z KB (estimated)
```

## Incremental Approach

**IMPORTANT**: Delete one item at a time, verify tests, then proceed.

Do NOT batch delete multiple items before running tests. This ensures:
- Easy rollback if something breaks
- Clear identification of which deletion caused issues
- Confidence in each removal
