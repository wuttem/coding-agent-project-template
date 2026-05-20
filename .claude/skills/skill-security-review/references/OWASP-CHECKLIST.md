# OWASP Top 10 Security Checklist

Detailed checklist for Django/Angular applications based on OWASP Top 10.

## 1. Injection (A03:2021)

### SQL Injection
- [ ] All database queries use Django ORM
- [ ] No string concatenation in raw queries
- [ ] `extra()` and `raw()` use parameterized queries
- [ ] User input never directly in query strings

```python
# WRONG
User.objects.raw(f"SELECT * FROM users WHERE name = '{name}'")

# CORRECT
User.objects.raw("SELECT * FROM users WHERE name = %s", [name])
```

### Command Injection
- [ ] No `os.system()` with user input
- [ ] No `subprocess` with `shell=True` and user input
- [ ] File paths validated and sanitized

## 2. Broken Authentication (A07:2021)

### Password Security
- [ ] Passwords hashed with Django's auth system
- [ ] Password strength requirements enforced
- [ ] Rate limiting on login attempts
- [ ] Account lockout after failed attempts

### Session Management
- [ ] Session cookies are HttpOnly
- [ ] Session cookies are Secure (HTTPS only)
- [ ] Session timeout configured
- [ ] Session invalidation on logout

### JWT (if used)
- [ ] Tokens have reasonable expiration
- [ ] Refresh tokens implemented securely
- [ ] Token validation on every request

## 3. Sensitive Data Exposure (A02:2021)

### Data in Transit
- [ ] HTTPS enforced (`SECURE_SSL_REDIRECT = True`)
- [ ] HSTS enabled (`SECURE_HSTS_SECONDS`)
- [ ] No sensitive data in URLs

### Data at Rest
- [ ] Database encryption enabled
- [ ] Sensitive fields encrypted
- [ ] Backup encryption enabled

### Logging
- [ ] No passwords in logs
- [ ] No tokens in logs
- [ ] No PII in debug logs
- [ ] Logs stored securely

## 4. XML External Entities (A05:2021)

- [ ] XML parsing disabled external entities
- [ ] JSON preferred over XML
- [ ] If XML needed, use `defusedxml`

## 5. Broken Access Control (A01:2021)

### Authorization
- [ ] Every view has permission check
- [ ] Object-level permissions implemented
- [ ] No direct object references exposed
- [ ] Admin functions protected

```python
# Every view should have
class InvoiceViewSet(viewsets.ModelViewSet):
    permission_classes = [IsAuthenticated, HasInvoicePermission]
    
    def get_queryset(self):
        return Invoice.objects.filter(company=self.request.user.company)
```

### CORS
- [ ] CORS whitelist configured
- [ ] No wildcard origins in production
- [ ] Credentials mode properly configured

## 6. Security Misconfiguration (A05:2021)

### Django Settings
- [ ] `DEBUG = False` in production
- [ ] `SECRET_KEY` from environment
- [ ] `ALLOWED_HOSTS` configured
- [ ] Security middleware enabled

```python
# Required security settings
SECURE_BROWSER_XSS_FILTER = True
SECURE_CONTENT_TYPE_NOSNIFF = True
X_FRAME_OPTIONS = 'DENY'
CSRF_COOKIE_SECURE = True
SESSION_COOKIE_SECURE = True
```

### Error Handling
- [ ] Custom error pages (no stack traces)
- [ ] Generic error messages to users
- [ ] Detailed errors only in logs

## 7. Cross-Site Scripting XSS (A03:2021)

### Django Templates
- [ ] Auto-escaping enabled (default)
- [ ] `|safe` filter used carefully
- [ ] `mark_safe()` reviewed

### Angular
- [ ] No `innerHTML` with user content
- [ ] `DomSanitizer` used for dynamic HTML
- [ ] `bypassSecurityTrust*` reviewed and justified

```typescript
// WRONG
element.innerHTML = userInput

// CORRECT
const sanitized = this.sanitizer.sanitize(SecurityContext.HTML, userInput)
```

### Content Security Policy
- [ ] CSP headers configured
- [ ] Inline scripts minimized
- [ ] External resources whitelisted

## 8. Insecure Deserialization (A08:2021)

- [ ] No `pickle` with untrusted data
- [ ] JSON deserialization validated
- [ ] No `eval()` or `exec()` with user data

## 9. Using Components with Known Vulnerabilities (A06:2021)

### Dependency Management
- [ ] `pip-audit` or `safety` in CI
- [ ] `npm audit` in CI
- [ ] Regular dependency updates
- [ ] No deprecated packages

```bash
# Check for vulnerabilities
pip-audit
npm audit
```

## 10. Insufficient Logging & Monitoring (A09:2021)

### Logging Requirements
- [ ] Authentication events logged
- [ ] Authorization failures logged
- [ ] Input validation failures logged
- [ ] Business-critical actions logged

### Monitoring
- [ ] Alerting on suspicious activity
- [ ] Rate limit violations monitored
- [ ] Error rate monitoring

## Django-Specific Checks

### CSRF Protection
- [ ] CSRF middleware enabled
- [ ] CSRF token in forms
- [ ] AJAX requests include CSRF token

### File Uploads
- [ ] File type validation
- [ ] File size limits
- [ ] Files stored outside web root
- [ ] Filename sanitization

```python
# File upload validation
def validate_file(file):
    allowed_types = ['application/pdf', 'image/jpeg', 'image/png']
    max_size = 10 * 1024 * 1024  # 10MB
    
    if file.content_type not in allowed_types:
        raise ValidationError("Invalid file type")
    if file.size > max_size:
        raise ValidationError("File too large")
```

## Angular-Specific Checks

### Route Guards
- [ ] Auth guards on protected routes
- [ ] Role-based route protection
- [ ] Lazy-loaded modules protected

### HTTP Interceptors
- [ ] Auth token added to requests
- [ ] Error handling for 401/403
- [ ] Request/response logging (dev only)

### Environment Files
- [ ] No secrets in environment.ts
- [ ] Production config separate
- [ ] Environment files in .gitignore
