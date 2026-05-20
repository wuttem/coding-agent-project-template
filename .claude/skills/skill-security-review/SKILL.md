---
name: skill-security-review
description: Comprehensive security review for Django/Angular applications. Use when adding authentication, handling user input, working with secrets, creating API endpoints, or implementing sensitive features.
---

# Security Review

Security analysis skill for Django backend and Angular frontend applications.

## When to Use

- Implementing authentication or authorization
- Handling user input or file uploads
- Creating new API endpoints
- Working with secrets or credentials
- Implementing payment or financial features
- Storing or transmitting sensitive data
- Integrating third-party APIs
- Before production deployments

## Instructions

### 1. Secrets Management

Check for hardcoded secrets:

```bash
rg "(api[_-]?key|password|secret|token)\s*[:=]" --type py --type ts
```

Verify secrets are in environment variables:
- Django: `os.environ.get('SECRET_KEY')`
- Angular: Environment files not committed

### 2. Input Validation

Verify all user inputs are validated:

**Django:**
- Serializers with field validation
- Form validation
- URL parameter validation

**Angular:**
- Reactive form validators
- Template-driven validation
- Sanitization of dynamic content

### 3. SQL Injection Prevention

Ensure Django ORM is used correctly:
- No raw SQL with string interpolation
- Use parameterized queries if raw SQL needed
- Check `extra()` and `raw()` usage

### 4. XSS Prevention

**Angular:**
- Use `DomSanitizer` for dynamic HTML
- Avoid `innerHTML` with user content
- Check `bypassSecurityTrust*` usage

**Django:**
- Template auto-escaping enabled
- `mark_safe()` used carefully
- JSON responses properly encoded

### 5. Authentication & Authorization

Check every endpoint has:
- Authentication requirement (or explicit `AllowAny`)
- Permission classes defined
- Object-level permissions where needed

### 6. Rate Limiting

Verify rate limiting on:
- Login endpoints
- API endpoints
- File upload endpoints
- Search/expensive operations

### 7. Security Checklist

Run through the checklist in [OWASP-CHECKLIST.md](references/OWASP-CHECKLIST.md) for comprehensive review.

## Output Format

Provide findings as:

```markdown
## Security Review: [Component/Feature]

### Critical Issues
- **[Issue]** at `file:line` - [Description] - [Fix]

### High Priority
- **[Issue]** at `file:line` - [Description] - [Fix]

### Medium Priority
- **[Issue]** at `file:line` - [Description] - [Fix]

### Checklist Status
- [x] No hardcoded secrets
- [x] Input validation present
- [ ] Rate limiting missing
...
```
