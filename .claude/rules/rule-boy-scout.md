### Boy Scout Rule — Continuous Improvement Mindset

> "Always leave the campground cleaner than you found it."  
> — Applied to code: **leave every file, function, or module slightly better.**

#### 1. Code Clarity & Readability
- When touching any file, **improve naming**, **remove dead code**, and **simplify logic** if it's safe to do so.
- Add missing docstrings, comments, or type hints where they clarify intent.
- Reformat inconsistent code or structure without changing behavior.
- Apply project conventions (lint rules, formatting, naming) even if nearby code doesn't fully follow them yet.

#### 2. Test Coverage
- **Write or improve tests** for code you modify, following standard patterns.
- **Prioritize tests for:** Business logic, complex algorithms, error handling, security-sensitive operations, and bug fixes.
- **Skip tests for:** Trivial code, generated code, pure data structures, simple CRUD without business rules (unless critical paths).
- If no tests exist for business-critical code, **create minimal baseline tests** before refactoring.
- For bug fixes, always add a test that would have failed before the fix.
- Evaluate if the area touched needs E2E coverage pragmatically, avoiding redundant coverage.

#### 3. Tech Debt Reduction
- When encountering poor patterns, **refactor small parts incrementally** instead of deferring everything.
- Add TODOs with context or ticket/issue references when you can't address debt immediately.
- Replace outdated dependencies, unused variables, or deprecated methods when safe.

#### 4. Consistency & Standards
- Align code with the current architecture, linting, and testing standards.
- If conventions are unclear, propose improvements via code comments or documentation updates.
- Avoid introducing new frameworks, patterns, or tools unless previously discussed with the team.

#### 5. Behavior Preservation
- Refactoring must not alter existing functionality unless the change is intentional and verified by tests.
- Use automated tests and CI to confirm behavioral consistency after cleanup.

#### 6. Pull Request Discipline
- Pull requests should reflect **intentional improvement**, not random edits.
- Document Boy Scout improvements in the description (e.g., "Refactored X for clarity," "Added missing test," "Simplified condition in Y").
- Reviewers should acknowledge and reward Boy Scout actions that raise code quality.

---

💡 *Goal: Continuous small improvements compound into a cleaner, more maintainable, and reliable codebase — every developer, every commit, every time.*
