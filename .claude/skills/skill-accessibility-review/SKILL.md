---
name: skill-accessibility-review
description: Review UI components and pages for WCAG 2.1 Level A and AA accessibility compliance. Use when creating UI components, working with forms, reviewing pull requests with frontend changes, adding Angular Material components, or when the user mentions accessibility, a11y, WCAG, or screen readers.
---

# Accessibility Review (WCAG 2.1)

Accessibility analysis skill for Angular frontend applications targeting WCAG 2.1 Level A and AA conformance.

## When to Use

- Creating or modifying UI components
- Building or updating forms
- Adding Angular Material components
- Reviewing PRs with frontend/template changes
- Implementing dialogs, tooltips, popovers
- Working with dynamic content (loading states, notifications, toasts)
- Adding navigation or routing changes
- Before production deployments of UI features

## Instructions

### 1. Automated Check (axe-core)

Run axe-core against the page or component. This catches ~30-40% of WCAG issues automatically.

**Playwright integration:**

```typescript
import AxeBuilder from '@axe-core/playwright';

test('page has no accessibility violations', async ({ page }) => {
  await page.goto('/target-page');
  const results = await new AxeBuilder({ page })
    .withTags(['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa'])
    .analyze();
  expect(results.violations).toEqual([]);
});
```

### 2. Text Alternatives (SC 1.1.1)

Check all non-text content:

- `<img>` elements have meaningful `alt` (not filename or "image")
- Decorative images use `alt=""`
- Icon buttons have `aria-label`: `<button aria-label="Close">X</button>`
- SVGs have `aria-hidden="true"` when decorative, or accessible name when informative
- `<mat-icon>` elements have `aria-hidden="true"` with text label on parent

### 3. Semantic Structure (SC 1.3.1, 1.3.2)

Verify semantic HTML usage:

- Headings use `<h1>`–`<h6>` (not styled `<p>` or `<div>`)
- Heading levels don't skip (`h1` → `h2` → `h3`, not `h1` → `h3`)
- One `<h1>` per page
- Lists use `<ul>`/`<ol>` with `<li>`
- Tables use `<th scope="col|row">`, `<caption>` or `aria-label`
- Landmark regions present: `<main>`, `<nav>`, `<header>`, `<footer>`
- DOM order matches visual reading order

### 4. Keyboard Navigation (SC 2.1.1, 2.1.2, 2.4.3, 2.4.7)

Test keyboard operability:

- All interactive elements reachable via `Tab`/`Shift+Tab`
- No keyboard traps (can always `Tab` or `Escape` away)
- Focus order matches logical reading order
- No positive `tabindex` values (only `0` or `-1`)
- Visible focus indicator on all interactive elements (min 2px, 3:1 contrast)
- Custom widgets follow WAI-ARIA APG keyboard patterns:
  - **Dialog:** Tab cycles inside, Escape closes, focus returns to trigger
  - **Menu:** Arrow keys between items, Enter selects, Escape closes
  - **Tabs:** Arrow Left/Right between tabs, Tab into panel
  - **Combobox:** Arrow Down opens list, arrows navigate, Enter selects

### 5. Color and Contrast (SC 1.4.1, 1.4.3, 1.4.11)

Verify contrast and color usage:

| Element | Minimum Ratio |
|---------|--------------|
| Normal text (<18pt) | 4.5:1 |
| Large text (≥18pt / ≥14pt bold) | 3:1 |
| UI components (borders, icons, focus rings) | 3:1 |
| Placeholder text | 4.5:1 |

- Color is never the sole means of conveying information
- Error states use both color AND text/icon
- Links in text have underline or 3:1 contrast vs surrounding text

### 6. Forms (SC 3.3.1, 3.3.2, 3.3.3, 3.3.4, 1.3.5)

Check form accessibility:

- Every input has a visible `<label>` (placeholder alone is NOT sufficient)
- Labels use `<label for="id">` or `<mat-label>`
- Required fields marked with `aria-required="true"` or `required`
- Error messages are specific ("Date must be DD.MM.YYYY" not "Invalid")
- Errors associated via `aria-describedby` pointing to error element
- Invalid fields marked with `aria-invalid="true"`
- Related fields grouped with `<fieldset>`/`<legend>`
- User data inputs use `autocomplete` attributes (`name`, `email`, `tel`, etc.)
- Financial/legal submissions are reversible or have confirmation step

### 7. ARIA Usage (SC 4.1.2)

Verify ARIA correctness:

**Five Rules of ARIA:**
1. Prefer native HTML over ARIA (`<button>` not `<div role="button">`)
2. Don't override native semantics
3. ARIA interactive elements must be keyboard accessible
4. Don't use `aria-hidden="true"` on focusable elements
5. All interactive elements must have an accessible name

**Common checks:**
- `aria-expanded` on toggle triggers (accordions, dropdowns)
- `aria-current="page"` on active navigation link
- `aria-live` regions always in DOM (not conditionally rendered)
- No duplicate IDs referenced by `aria-labelledby`/`aria-describedby`
- ARIA roles have required children (`role="menu"` → `role="menuitem"`)

### 8. Angular SPA Patterns (SC 2.4.2, 4.1.3)

Check SPA-specific requirements:

**Route changes:**
- `document.title` updates on every route change
- Focus moves to `<h1>` or `<main>` after navigation
- Use `LiveAnnouncer` for route change announcements

**Dynamic content:**
- Status messages use `role="status"` or `aria-live="polite"`
- Error alerts use `role="alert"` or `aria-live="assertive"`
- Loading states announced ("Loading..." → "Content loaded")

**Live region anti-pattern (broken):**
```html
@if (showError) {
  <div aria-live="assertive">{{ errorMessage }}</div>
}
```

**Correct pattern:**
```html
<div aria-live="assertive" role="alert">
  {{ showError ? errorMessage : '' }}
</div>
```

**Or use CDK LiveAnnouncer:**
```typescript
import { LiveAnnouncer } from '@angular/cdk/a11y';

this.liveAnnouncer.announce(message, 'assertive');
```

**Dialog focus management:**
- Focus moves to first focusable element on open (Material Dialog handles this)
- Tab/Shift+Tab cycles within dialog
- Escape closes dialog
- Focus returns to trigger element on close
- Background content gets `inert` or `aria-hidden="true"`

### 9. Responsive and Visual (SC 1.4.4, 1.4.10, 1.4.12, 1.4.13)

- Text resizable to 200% without loss of content
- Content reflows at 320px width (400% zoom) without horizontal scroll
- Content works when text spacing is overridden (line-height 1.5x, letter-spacing 0.12em)
- Tooltips/popovers are dismissible (Escape), hoverable, and persistent
- No fixed-height containers that clip overflowed text

### 10. Angular Material Component Notes

| Component | Key Check |
|-----------|-----------|
| `mat-table` | Has `aria-label`. Sort headers have `aria-sort`. |
| `mat-dialog` | Has `aria-label` or `aria-labelledby`. |
| `mat-select` | Has `mat-label`. |
| `mat-autocomplete` | Input has a label. |
| `mat-snackbar` | Check `politeness` config matches urgency. |
| `mat-datepicker` | Associated input has a label. |
| `mat-tooltip` | Trigger element is focusable (keyboard accessible). |
| `mat-checkbox` | Label is provided. |

## Output Format

Provide findings as:

```markdown
## Accessibility Review: [Component/Feature]

### Critical (Level A violations)
- **[Issue]** at `file:line` — [Description] — [Fix]

### High Priority (Level AA violations)
- **[Issue]** at `file:line` — [Description] — [Fix]

### Recommendations (best practices)
- **[Issue]** at `file:line` — [Description] — [Fix]

### Checklist Status
- [x] Text alternatives present
- [x] Semantic structure correct
- [ ] Keyboard navigation — missing focus management on dialog close
- [x] Color contrast meets 4.5:1
- [x] Form labels and error handling
- [x] ARIA usage correct
- [ ] SPA route announcements — title not updating
- [x] Responsive/visual checks
```

## Additional Resources

- For full WCAG 2.1 criteria, axe-core rules, and detailed checklists, see [WCAG-CHECKLIST.md](references/WCAG-CHECKLIST.md)
