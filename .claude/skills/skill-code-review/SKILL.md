---
name: skill-code-review
description: Comprehensive security and quality review of uncommitted changes for Angular/TypeScript and Python/Django. User-triggered only.
disable-model-invocation: true
---

# Code Review - Security & Quality Check

Comprehensive security and quality review of uncommitted changes for Angular TypeScript and Python Django codebases.

Do a git diff and pretend you're a senior dev doing a code review and you HATE this implementation. What would you criticize? What edge cases am I missing?

## Get Changed Files

```bash
git diff --name-only HEAD
git diff HEAD
```

## Security Issues (CRITICAL)

### Secrets & Credentials
- [ ] Hardcoded API keys, tokens, passwords
- [ ] Secrets in configuration files
- [ ] Credentials in git history

### Injection Vulnerabilities

**Django/Python:**
- [ ] Raw SQL with string interpolation
- [ ] `extra()` or `raw()` without parameterization
- [ ] Command injection via `os.system()`, `subprocess` with `shell=True`

**Angular/TypeScript:**
- [ ] Unsanitized HTML in templates
- [ ] `innerHTML` with user content
- [ ] `bypassSecurityTrust*` usage

### Authentication & Authorization

**Django:**
- [ ] Missing `permission_classes` on views
- [ ] Missing `@login_required` or `IsAuthenticated`
- [ ] Object-level permission checks missing
- [ ] Sensitive operations without authorization

**Angular:**
- [ ] Missing route guards on protected routes
- [ ] Token stored in localStorage (should be httpOnly cookie)
- [ ] Missing auth interceptor

### Input Validation
- [ ] Unvalidated user input
- [ ] Missing serializer validation (Django)
- [ ] Missing form validators (Angular)
- [ ] File upload without type/size checks

### OWASP Top 10 Quick Check
- [ ] A01: Broken Access Control
- [ ] A02: Cryptographic Failures (sensitive data exposure)
- [ ] A03: Injection (SQL, Command, XSS)
- [ ] A07: Authentication/Session issues

## Code Quality (HIGH)

### Size & Complexity
- [ ] Functions > 50 lines (should be split)
- [ ] Files > 800 lines (should be split)
- [ ] Nesting depth > 4 levels (use early returns)
- [ ] Cyclomatic complexity too high

### Error Handling
- [ ] Missing try/catch blocks
- [ ] Empty catch blocks
- [ ] Generic error messages hiding details

### Code Smells
- [ ] console.log/print() statements
- [ ] Commented-out code
- [ ] TODO/FIXME without ticket reference
- [ ] Duplicate code

## Django-Specific (HIGH)

- [ ] N+1 query patterns (missing `select_related`/`prefetch_related`)
- [ ] Missing `@transaction.atomic` for multi-model operations
- [ ] Missing `.only()` or `.defer()` for large querysets
- [ ] Signals without proper error handling
- [ ] Missing database indexes for filtered fields

## Angular-Specific (HIGH)

- [ ] Memory leaks (missing unsubscribe)
- [ ] Change detection issues (missing OnPush)
- [ ] Improper async pipe usage
- [ ] Missing loading/error states

## Best Practices (MEDIUM)

- [ ] Mutation patterns (use spread operator/immutable)
- [ ] Missing tests for new code
- [ ] Accessibility issues (missing ARIA labels)
- [ ] Magic numbers without constants
- [ ] Poor variable/function naming

## Generate Report

For each issue:

```markdown
### [CRITICAL/HIGH/MEDIUM/LOW] Issue Title

**File:** `path/to/file.py:42`

**Issue:** Description of the problem

**Why it matters:** Impact if not fixed

**Fix:**
```python
# Before
vulnerable_code()

# After
safe_code()
```
```

## Summary and Block Decision

| Severity | Count |
|----------|-------|
| CRITICAL | X |
| HIGH | Y |
| MEDIUM | Z |
| LOW | W |

**Commit Block Status:** [BLOCKED / APPROVED]

- **BLOCKED**: CRITICAL or HIGH issues found - must be resolved
- **APPROVED**: Only MEDIUM/LOW issues - can merge with caution

**Never approve code with security vulnerabilities!**

For deep security analysis, use the `skill-security-review` skill.
