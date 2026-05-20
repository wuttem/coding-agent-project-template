# WCAG 2.1 Comprehensive Accessibility Reference

> W3C Recommendation — Total: **78 Success Criteria** (61 from WCAG 2.0 + 17 new in 2.1)
> Conformance Levels: A (basic) → AA (standard compliance target) → AAA (enhanced)

---

## 1. Perceivable

> Information and user interface components must be presentable to users in ways they can perceive.

### Guideline 1.1 — Text Alternatives

| SC | Name | Level | Requirement |
|----|------|-------|-------------|
| 1.1.1 | Non-text Content | A | All images, icons, buttons, and non-text elements must have text alternatives (`alt`, `aria-label`, `aria-labelledby`). Decorative images use `alt=""`. Controls must have accessible names. |

### Guideline 1.2 — Time-based Media

| SC | Name | Level | Requirement |
|----|------|-------|-------------|
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Transcript for audio-only. Transcript or audio track for video-only. |
| 1.2.2 | Captions (Prerecorded) | A | Prerecorded video with audio must have synchronized captions. |
| 1.2.3 | Audio Description or Media Alternative | A | Audio description or full text transcript for prerecorded synchronized media. |
| 1.2.4 | Captions (Live) | AA | Live audio in synchronized media must have real-time captions. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Prerecorded video must have audio description for important visual information. |

### Guideline 1.3 — Adaptable

| SC | Name | Level | Requirement |
|----|------|-------|-------------|
| 1.3.1 | Info and Relationships | A | Semantic HTML: headings, lists, tables with `th`/`scope`, labels, landmarks. Visual information also conveyed programmatically. |
| 1.3.2 | Meaningful Sequence | A | DOM order matches visual reading order. CSS must not rearrange meaning. |
| 1.3.3 | Sensory Characteristics | A | Instructions don't rely solely on shape, color, size, location, or sound. |
| 1.3.4 | Orientation | AA | No orientation lock unless essential. **NEW IN 2.1** |
| 1.3.5 | Identify Input Purpose | AA | User data inputs use `autocomplete` attributes. **NEW IN 2.1** |

### Guideline 1.4 — Distinguishable

| SC | Name | Level | Requirement |
|----|------|-------|-------------|
| 1.4.1 | Use of Color | A | Color is not the only means of conveying information. Errors need color AND text/icon. |
| 1.4.2 | Audio Control | A | Auto-playing audio >3s has pause/stop/volume control. |
| 1.4.3 | Contrast (Minimum) | AA | Normal text: 4.5:1. Large text (18pt/14pt bold): 3:1. |
| 1.4.4 | Resize Text | AA | Text resizable to 200% without loss. Use `rem`/`em`/`%`. |
| 1.4.5 | Images of Text | AA | Don't use images of text when CSS can achieve the same effect. |
| 1.4.10 | Reflow | AA | Single column at 320px width (400% zoom) without horizontal scrolling. **NEW IN 2.1** |
| 1.4.11 | Non-text Contrast | AA | UI components and graphics: 3:1 minimum contrast. **NEW IN 2.1** |
| 1.4.12 | Text Spacing | AA | Content works with overridden line-height (1.5x), paragraph spacing (2x), letter-spacing (0.12em), word-spacing (0.16em). **NEW IN 2.1** |
| 1.4.13 | Content on Hover or Focus | AA | Tooltips: dismissible (Escape), hoverable, persistent. **NEW IN 2.1** |

---

## 2. Operable

> User interface components and navigation must be operable.

### Guideline 2.1 — Keyboard Accessible

| SC | Name | Level | Requirement |
|----|------|-------|-------------|
| 2.1.1 | Keyboard | A | All functionality operable via keyboard. |
| 2.1.2 | No Keyboard Trap | A | Focus can always be moved away (Tab, Shift+Tab, Escape). |
| 2.1.4 | Character Key Shortcuts | A | Single-character shortcuts must be remappable, disableable, or focus-scoped. **NEW IN 2.1** |

### Guideline 2.2 — Enough Time

| SC | Name | Level | Requirement |
|----|------|-------|-------------|
| 2.2.1 | Timing Adjustable | A | Time limits: turn off, adjust (10x), or extend (warned 20s before). |
| 2.2.2 | Pause, Stop, Hide | A | Moving/auto-updating content (>5s): pause/stop/hide mechanism. |

### Guideline 2.3 — Seizures

| SC | Name | Level | Requirement |
|----|------|-------|-------------|
| 2.3.1 | Three Flashes or Below Threshold | A | No content flashes >3 times/second. |

### Guideline 2.4 — Navigable

| SC | Name | Level | Requirement |
|----|------|-------|-------------|
| 2.4.1 | Bypass Blocks | A | Skip navigation link or landmark regions. |
| 2.4.2 | Page Titled | A | Descriptive, unique `<title>`. Update on SPA route changes. |
| 2.4.3 | Focus Order | A | Logical focus order. No positive `tabindex`. |
| 2.4.4 | Link Purpose (In Context) | A | Link purpose clear from text or context. No "click here". |
| 2.4.5 | Multiple Ways | AA | At least two ways to find pages (nav, search, sitemap). |
| 2.4.6 | Headings and Labels | AA | Headings and labels are descriptive. |
| 2.4.7 | Focus Visible | AA | Visible focus indicator (min 2px, 3:1 contrast). |

### Guideline 2.5 — Input Modalities

| SC | Name | Level | Requirement |
|----|------|-------|-------------|
| 2.5.1 | Pointer Gestures | A | Multi-point gestures have single-pointer alternatives. **NEW IN 2.1** |
| 2.5.2 | Pointer Cancellation | A | Actions fire on up-event (not down-event). **NEW IN 2.1** |
| 2.5.3 | Label in Name | A | Accessible name contains visible text label. **NEW IN 2.1** |
| 2.5.4 | Motion Actuation | A | Motion-triggered features have UI alternatives. **NEW IN 2.1** |

---

## 3. Understandable

> Information and operation of user interface must be understandable.

### Guideline 3.1 — Readable

| SC | Name | Level | Requirement |
|----|------|-------|-------------|
| 3.1.1 | Language of Page | A | `<html lang="de">` (or appropriate language code). |
| 3.1.2 | Language of Parts | AA | Content in different language marked with `lang` attribute. |

### Guideline 3.2 — Predictable

| SC | Name | Level | Requirement |
|----|------|-------|-------------|
| 3.2.1 | On Focus | A | Focus doesn't trigger context changes. |
| 3.2.2 | On Input | A | Input changes don't trigger unexpected context changes. |
| 3.2.3 | Consistent Navigation | AA | Navigation in same order across pages. |
| 3.2.4 | Consistent Identification | AA | Same functionality identified consistently. |

### Guideline 3.3 — Input Assistance

| SC | Name | Level | Requirement |
|----|------|-------|-------------|
| 3.3.1 | Error Identification | A | Errors described in text. Identify field and describe error specifically. |
| 3.3.2 | Labels or Instructions | A | Every input has a visible label. Placeholder alone is NOT sufficient. |
| 3.3.3 | Error Suggestion | AA | Provide correction suggestions when known. |
| 3.3.4 | Error Prevention (Legal, Financial) | AA | Reversible, checked, or confirmed submissions. |

---

## 4. Robust

> Content must be interpreted reliably by assistive technologies.

### Guideline 4.1 — Compatible

| SC | Name | Level | Requirement |
|----|------|-------|-------------|
| 4.1.1 | Parsing | A | Valid HTML, unique IDs, proper nesting. |
| 4.1.2 | Name, Role, Value | A | All components have accessible name, role, and states/values. |
| 4.1.3 | Status Messages | AA | Status messages use `role="status"`, `role="alert"`, or `aria-live`. **NEW IN 2.1** |

---

## 5. New in WCAG 2.1 vs 2.0

### Level A (5 new)

| SC | Name | Focus Area |
|----|------|------------|
| 2.1.4 | Character Key Shortcuts | Speech Input |
| 2.5.1 | Pointer Gestures | Mobile |
| 2.5.2 | Pointer Cancellation | Mobile |
| 2.5.3 | Label in Name | Speech Input |
| 2.5.4 | Motion Actuation | Mobile |

### Level AA (7 new)

| SC | Name | Focus Area |
|----|------|------------|
| 1.3.4 | Orientation | Mobile |
| 1.3.5 | Identify Input Purpose | Cognitive |
| 1.4.10 | Reflow | Low Vision |
| 1.4.11 | Non-text Contrast | Low Vision |
| 1.4.12 | Text Spacing | Low Vision |
| 1.4.13 | Content on Hover or Focus | Low Vision |
| 4.1.3 | Status Messages | Screen Readers |

### Level AAA (5 new)

| SC | Name | Focus Area |
|----|------|------------|
| 1.3.6 | Identify Purpose | Cognitive |
| 2.2.6 | Timeouts | Cognitive |
| 2.3.3 | Animation from Interactions | Vestibular |
| 2.5.5 | Target Size (44x44 CSS px) | Motor |
| 2.5.6 | Concurrent Input Mechanisms | Motor |

---

## 6. Color Contrast Requirements

### Text Contrast (SC 1.4.3 + 1.4.6)

| Text Type | Level AA | Level AAA |
|-----------|----------|-----------|
| Normal text (<18pt / <14pt bold) | **4.5:1** | **7:1** |
| Large text (≥18pt / ≥14pt bold) | **3:1** | **4.5:1** |

### Non-text Contrast (SC 1.4.11) — Level AA

| Element | Minimum | Examples |
|---------|---------|----------|
| UI Components | **3:1** | Button borders, input borders, focus indicators, toggle switches |
| Graphical Objects | **3:1** | Chart segments, meaningful icons, infographic elements |

### Exceptions

- Disabled/inactive UI components
- Logotypes and brand names
- Decorative images and incidental text

### Tools

- Browser DevTools color picker (shows contrast ratio)
- WebAIM Contrast Checker
- axe-core `color-contrast` rule

---

## 7. Keyboard Navigation

### Key Mapping

| Key | Expected Behavior |
|-----|-------------------|
| `Tab` | Next interactive element |
| `Shift+Tab` | Previous interactive element |
| `Enter` | Activate buttons, links, submit |
| `Space` | Activate buttons, toggle checkboxes, expand dropdowns |
| `Escape` | Close dialogs, dismiss popovers |
| `Arrow Keys` | Navigate within widgets (menus, tabs, radio groups) |
| `Home/End` | First/last item in lists/menus |

### Widget Keyboard Patterns (WAI-ARIA APG)

| Widget | Tab | Internal Navigation |
|--------|-----|---------------------|
| Dialog | Cycles within. Escape closes. Focus returns to trigger. | Tab between elements inside |
| Menu | One Tab stop. Focus first item on open. | Arrows between items. Enter selects. Escape closes. |
| Tabs | One Tab stop for tab list. Tab into panel. | Arrow Left/Right between tabs. |
| Radio Group | One Tab stop. | Arrows to select. |
| Combobox | Tab to input. | Arrow Down opens list. Arrows navigate. Enter selects. Escape closes. |
| Accordion | Each header is a Tab stop. | Enter/Space expand/collapse. |

### Focus Management Rules

1. Logical focus order matching visual reading order
2. No keyboard traps — always escapable
3. Visible focus indicator (2px+, 3:1 contrast)
4. No positive `tabindex` — only `0` or `-1`
5. After actions (dialog open, delete, navigate), move focus to appropriate element

---

## 8. Form Accessibility

### Labels and Structure

| Requirement | Implementation |
|-------------|---------------|
| Visible label for every input | `<label for="id">` or `<mat-label>` |
| Placeholder is NOT a label | Always use `<label>` alongside placeholder |
| Group related fields | `<fieldset>` + `<legend>` for radio/checkbox groups |
| Required fields | `aria-required="true"` or HTML `required` |
| Input purpose | `autocomplete="name"`, `autocomplete="email"`, etc. |

### Error Handling

| Requirement | Implementation |
|-------------|---------------|
| Identify errors in text | Show error message text, don't rely on color alone |
| Specific error descriptions | "Date must be DD.MM.YYYY" not "Invalid value" |
| Associate errors with fields | `aria-describedby` pointing to error element |
| Mark invalid fields | `aria-invalid="true"` |
| Suggest corrections | Provide format hints when system knows the correct format |
| Prevent irreversible errors | Confirm/review/undo for financial/legal/data-deletion |

### Angular Material Form Pattern

```html
<mat-form-field>
  <mat-label>Invoice Date</mat-label>
  <input matInput [formControl]="dateCtrl"
         [attr.aria-invalid]="dateCtrl.invalid"
         [attr.aria-describedby]="'date-error'">
  <mat-error id="date-error">Date must be in DD.MM.YYYY format</mat-error>
</mat-form-field>
```

---

## 9. ARIA Patterns

### Landmark Roles

| Role | HTML Equivalent | Purpose |
|------|----------------|---------|
| `banner` | `<header>` (top-level) | Site header |
| `navigation` | `<nav>` | Navigation links |
| `main` | `<main>` | Primary content (one per page) |
| `complementary` | `<aside>` | Supporting content |
| `contentinfo` | `<footer>` (top-level) | Site footer |
| `search` | `<search>` | Search functionality |

### Five Rules of ARIA

1. Prefer native HTML over ARIA
2. Don't override native semantics
3. ARIA interactive elements must be keyboard accessible
4. Don't use `aria-hidden="true"` on focusable elements
5. All interactive elements must have an accessible name

### Common Mistakes

| Mistake | Fix |
|---------|-----|
| `<div role="button">` without keyboard handling | Use `<button>` or add `tabindex="0"` + key events |
| `aria-label` contradicts visible text | Match `aria-label` to visible text (SC 2.5.3) |
| `aria-live` on conditionally rendered elements | Keep live region always in DOM, update text content |
| Overusing `aria-live="assertive"` | Use `polite` for most; `assertive` only for critical errors |
| Missing `aria-expanded` on toggles | Add `aria-expanded="true/false"` to trigger |
| `aria-hidden="true"` on parent of focusable children | Remove focusable descendants or use `inert` |
| Duplicate IDs for `aria-labelledby` | Ensure all IDs are unique |

---

## 10. Angular / SPA Challenges

### Route Changes
- Update `document.title` on every navigation
- Move focus to `<h1>` or `<main>` after route change
- Announce via `LiveAnnouncer`

### Live Regions
- Keep `aria-live` elements always in DOM
- Don't use `@if`/`*ngIf` to create/destroy live regions
- Use CDK `LiveAnnouncer` as alternative

### Dialog Focus
- Focus to first element on open (Material Dialog handles this)
- Tab cycles within dialog
- Escape closes
- Focus returns to trigger on close
- Background gets `inert` or `aria-hidden="true"`

### Angular Material Notes

| Component | Check |
|-----------|-------|
| `mat-table` | `aria-label`, `aria-sort` on sort headers |
| `mat-dialog` | `aria-label` or `aria-labelledby` |
| `mat-select` | `mat-label` present |
| `mat-autocomplete` | Input has label |
| `mat-snackbar` | `politeness` config matches urgency |
| `mat-tooltip` | Trigger is focusable |

---

## 11. Automated Checks (axe-core Rules)

### Images and Text Alternatives
| Rule | SC | Description |
|------|----|-------------|
| `image-alt` | 1.1.1 A | `<img>` must have `alt` |
| `svg-img-alt` | 1.1.1 A | SVG with `img` role needs accessible name |
| `role-img-alt` | 1.1.1 A | `role="img"` needs accessible name |
| `input-image-alt` | 1.1.1 A | `<input type="image">` must have `alt` |

### Structure
| Rule | SC | Description |
|------|----|-------------|
| `heading-order` | 1.3.1 A | Heading levels increase by one |
| `list` / `listitem` | 1.3.1 A | Proper list nesting |
| `th-has-data-cells` | 1.3.1 A | Table headers associated with cells |

### Contrast
| Rule | SC | Description |
|------|----|-------------|
| `color-contrast` | 1.4.3 AA | Text meets minimum contrast |
| `link-in-text-block` | 1.4.1 A | Links distinguishable by more than color |

### Forms
| Rule | SC | Description |
|------|----|-------------|
| `label` | 1.3.1 A | Form elements have labels |
| `autocomplete-valid` | 1.3.5 AA | Valid `autocomplete` values |
| `select-name` | 4.1.2 A | Selects have accessible name |

### ARIA
| Rule | SC | Description |
|------|----|-------------|
| `aria-allowed-attr` | 4.1.2 A | Valid ARIA attributes for role |
| `aria-required-attr` | 4.1.2 A | Required ARIA attributes present |
| `aria-valid-attr-value` | 4.1.2 A | Valid ARIA values |
| `aria-hidden-focus` | 4.1.2 A | No focusable elements inside `aria-hidden` |
| `aria-roles` | 4.1.2 A | Valid ARIA roles |

### Navigation and Document
| Rule | SC | Description |
|------|----|-------------|
| `document-title` | 2.4.2 A | Page has `<title>` |
| `html-has-lang` | 3.1.1 A | `<html>` has `lang` |
| `link-name` / `button-name` | 4.1.2 A | Links and buttons have text |
| `bypass` | 2.4.1 A | Skip navigation mechanism |
| `tabindex` | 2.4.3 A | No `tabindex` > 0 |
| `duplicate-id-aria` | 4.1.1 A | ARIA-referenced IDs unique |
| `meta-viewport` | 1.4.4 AA | Zoom not disabled |

---

## 12. Manual Checks

### Content Quality (cannot be automated)

| Check | SC | What to Verify |
|-------|----|----------------|
| Alt text accuracy | 1.1.1 A | Is alt text meaningful? Not "image" or filename. |
| Heading hierarchy correctness | 1.3.1 A | Do headings reflect content structure? |
| Link text meaningfulness | 2.4.4 A | Purpose clear from text in context? |
| Error message helpfulness | 3.3.1 A | Specific, clear, in user's language? |
| Reading order correctness | 1.3.2 A | DOM order matches visual intent? |

### Visual and Interaction

| Check | SC | What to Verify |
|-------|----|----------------|
| Focus order logic | 2.4.3 A | Tab order logical and predictable? |
| Focus visibility | 2.4.7 AA | Focus ring visible on all backgrounds? |
| Keyboard completeness | 2.1.1 A | Every action possible with keyboard? |
| No keyboard traps | 2.1.2 A | Can always move focus away? |
| Text spacing override | 1.4.12 AA | Content usable with overridden spacing? |
| Reflow at 320px | 1.4.10 AA | No horizontal scroll at 400% zoom? |
| Hover/focus content | 1.4.13 AA | Dismissible, hoverable, persistent? |

### Screen Reader Testing

| Platform | Screen Reader | Browser |
|----------|---------------|---------|
| Windows | NVDA (free) | Firefox, Chrome |
| Windows | JAWS | Chrome, Edge |
| macOS | VoiceOver | Safari |
| iOS | VoiceOver | Safari |
| Android | TalkBack | Chrome |

Minimum: NVDA + Firefox/Chrome (covers ~60% of desktop SR users).

---

## 13. Quick Reference Checklists

### Level A — Must-Have Basics

- [ ] All images have appropriate alt text (1.1.1)
- [ ] Video has captions, audio-only has transcripts (1.2.1–1.2.3)
- [ ] Semantic HTML for structure (1.3.1)
- [ ] DOM order matches visual order (1.3.2)
- [ ] Instructions don't rely on sensory characteristics alone (1.3.3)
- [ ] Color is not the only means of conveying information (1.4.1)
- [ ] Auto-playing audio can be stopped (1.4.2)
- [ ] All functionality accessible via keyboard (2.1.1)
- [ ] No keyboard traps (2.1.2)
- [ ] Single-character shortcuts remappable/disableable (2.1.4)
- [ ] Time limits adjustable (2.2.1)
- [ ] Moving content can be paused (2.2.2)
- [ ] No flashing >3 times/second (2.3.1)
- [ ] Skip navigation exists (2.4.1)
- [ ] Pages have descriptive titles (2.4.2)
- [ ] Focus order is logical (2.4.3)
- [ ] Link purpose clear from context (2.4.4)
- [ ] Multi-point gestures have alternatives (2.5.1)
- [ ] Pointer actions cancellable (2.5.2)
- [ ] Visible labels match accessible names (2.5.3)
- [ ] Motion-triggered actions have UI alternatives (2.5.4)
- [ ] Page language set (3.1.1)
- [ ] Focus doesn't trigger context changes (3.2.1)
- [ ] Input doesn't trigger unexpected changes (3.2.2)
- [ ] Errors identified in text (3.3.1)
- [ ] Form fields have labels (3.3.2)
- [ ] Valid HTML, unique IDs (4.1.1)
- [ ] All components have name, role, value (4.1.2)

### Level AA — Standard Compliance Target

- [ ] Live captions for live video (1.2.4)
- [ ] Audio description for prerecorded video (1.2.5)
- [ ] Content works in both orientations (1.3.4)
- [ ] Input fields identify purpose via autocomplete (1.3.5)
- [ ] Text contrast: 4.5:1 normal, 3:1 large (1.4.3)
- [ ] Text resizable to 200% (1.4.4)
- [ ] No images of text (1.4.5)
- [ ] Content reflows at 320px without horizontal scroll (1.4.10)
- [ ] Non-text elements have 3:1 contrast (1.4.11)
- [ ] Content works with overridden text spacing (1.4.12)
- [ ] Hover/focus content dismissible, hoverable, persistent (1.4.13)
- [ ] Multiple ways to find pages (2.4.5)
- [ ] Headings and labels descriptive (2.4.6)
- [ ] Focus indicator visible (2.4.7)
- [ ] Language of parts identified (3.1.2)
- [ ] Consistent navigation (3.2.3)
- [ ] Consistent identification (3.2.4)
- [ ] Error suggestions provided (3.3.3)
- [ ] Financial/legal submissions reversible/confirmable (3.3.4)
- [ ] Status messages programmatically determinable (4.1.3)

---

*Sources: W3C WCAG 2.1, WAI-ARIA Authoring Practices Guide, axe-core rule documentation, Angular Accessibility Guide, WebAIM.*
