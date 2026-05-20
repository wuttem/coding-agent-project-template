---
name: skill-plan
description: Restate requirements, assess risks, and create a step-by-step implementation plan. Wait for user confirmation before any code. User-triggered only.
disable-model-invocation: true
---

# Plan - Implementation Planning

Restate requirements, assess risks, and create a step-by-step implementation plan. WAIT for user confirmation before touching any code.

## When to Use

Use this command when:
- Starting a new feature or user story
- Making significant architectural changes
- Working on complex refactoring
- Multiple files/components will be affected
- Requirements are unclear or ambiguous

## Planning Process

### 1. Restate Requirements

Before planning, restate the requirements in clear terms:
- What is being requested?
- What are the success criteria?
- What assumptions are being made?

### 2. Analyze Codebase

Investigate the existing codebase:
- Identify affected files and components
- Review similar implementations for patterns
- Check for reusable code or utilities
- Note any technical debt that might impact the work

### 3. Create Implementation Plan

Structure the plan with:

```markdown
# Implementation Plan: [Feature Name]

## Overview
[2-3 sentence summary of what will be built]

## Requirements
- [Requirement 1]
- [Requirement 2]

## Affected Files
- `path/to/file.ts` - [What changes]
- `path/to/file.py` - [What changes]

## Implementation Phases

### Phase 1: [Phase Name]
1. **[Step Name]** (File: `path/to/file`)
   - Action: Specific action to take
   - Why: Reason for this step
   - Risk: Low/Medium/High

### Phase 2: [Phase Name]
...

## Testing Strategy
- Unit tests: [What to test]
- Integration tests: [What flows to test]
- E2E tests: [User journeys if applicable]

## Risks & Mitigations
- **Risk**: [Description]
  - Mitigation: [How to address]

## Out of Scope
- [What is NOT included in this work]
```

### 4. Wait for Confirmation

**CRITICAL**: After presenting the plan, explicitly ask:

> "Does this plan look correct? Should I proceed with implementation, or would you like to modify anything?"

Do NOT start coding until the user confirms with "yes", "proceed", "go ahead", or similar affirmative response.

## Best Practices

1. **Be Specific**: Use exact file paths, function names, class names
2. **Consider Edge Cases**: Think about error scenarios, null values, empty states
3. **Minimize Changes**: Prefer extending existing code over rewriting
4. **Maintain Patterns**: Follow existing project conventions
5. **Enable Testing**: Structure changes to be easily testable
6. **Think Incrementally**: Each step should be independently verifiable

## Red Flags to Check

When analyzing the codebase, flag potential issues:
- Large functions (>50 lines)
- Deep nesting (>4 levels)
- Duplicated code
- Missing error handling
- Hardcoded values
- Missing tests
- N+1 query patterns (Django)
- Performance bottlenecks
