---
name: skill-build-fix
description: Incrementally fix TypeScript, Angular, and Python build errors with minimal changes. User-triggered only.
disable-model-invocation: true
---

# Build Fix - Incremental Error Resolution

Incrementally fix TypeScript, Angular, and Python build errors with minimal changes.

## When to Use

Use this command when:
- `ng build` or `ng serve` fails with errors
- TypeScript type errors are blocking development
- Python/Django tests or linting fails
- CI/CD pipeline reports build failures

## Build Fix Process

### 1. Collect All Errors

Run the appropriate build command and capture ALL errors:

```bash
# Angular/TypeScript
ng build 2>&1 | head -100

# Python/Django
python manage.py check
flake8 backend/
```

### 2. Categorize and Prioritize

Group errors by type and fix in this order:
1. **Import/Module errors** - Missing imports, circular dependencies
2. **Type errors** - Type mismatches, missing type annotations
3. **Syntax errors** - Malformed code
4. **Linting errors** - Style violations

### 3. Fix One Error at a Time

For each error:

1. **Show error context** (5 lines before/after)
2. **Explain the issue** in plain terms
3. **Propose minimal fix** - smallest change that resolves the error
4. **Apply fix**
5. **Re-run build** to verify
6. **Confirm error is resolved** before moving to next

### 4. Stop Conditions

Stop fixing and report if:
- A fix introduces new errors (rollback and reassess)
- Same error persists after 3 attempts
- User requests pause
- Fix would require architectural changes

## Common Error Patterns

### TypeScript/Angular

**Missing Type Annotation**
```typescript
// Error: Parameter 'x' implicitly has 'any' type
function process(x) { }

// Fix: Add type
function process(x: string) { }
```

**Null/Undefined Check**
```typescript
// Error: Object is possibly 'undefined'
const name = user.name.toUpperCase()

// Fix: Optional chaining
const name = user?.name?.toUpperCase() ?? ''
```

**Import Error**
```typescript
// Error: Cannot find module '@app/shared'
import { Util } from '@app/shared'

// Fix: Check tsconfig paths or use relative import
import { Util } from '../../shared'
```

### Python/Django

**Type Hint Missing**
```python
# Error: Missing type annotation for 'data'
def process(data):
    pass

# Fix: Add type hint
def process(data: dict) -> None:
    pass
```

**Import Error**
```python
# Error: No module named 'utils'
from utils import helper

# Fix: Use correct import path
from transaction.utils import helper
```

## Minimal Diff Strategy

**CRITICAL**: Make the smallest possible change to fix each error.

**DO:**
- Add missing type annotations
- Add null checks where needed
- Fix import statements
- Add missing dependencies

**DON'T:**
- Refactor unrelated code
- Change architecture
- Rename variables (unless causing error)
- Add new features
- Optimize performance

## Summary Report

After fixing, provide:

```markdown
## Build Fix Summary

**Errors Fixed:** X
**Errors Remaining:** Y
**New Errors Introduced:** Z (should be 0)

### Changes Made
1. `file.ts:42` - Added type annotation for parameter
2. `file.py:15` - Fixed import path

### Build Status
- [x] TypeScript compilation passes
- [x] Angular build succeeds
- [x] Python linting passes
- [ ] Tests pass (run separately)
```
