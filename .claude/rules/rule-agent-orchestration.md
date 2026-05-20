# Agent Orchestration - Parallel Task Execution

## When to Use Parallel Agents

Use the Task tool with parallel execution when:
- Multiple independent investigations are needed
- Different parts of the codebase need analysis
- Complex problems benefit from multiple perspectives

## Parallel vs Sequential

### Use Parallel Execution For:

```markdown
# GOOD: Independent tasks - run in parallel
Launch 3 agents simultaneously:
1. Agent 1: Analyze authentication flow in backend/auth/
2. Agent 2: Review frontend components in webclient/libs/auth/
3. Agent 3: Check integration tests in apps/app-integration/
```

### Use Sequential Execution For:

```markdown
# Tasks with dependencies - run sequentially
1. First: Analyze the data model
2. Then: Review the API that uses that model
3. Finally: Check the frontend that calls the API
```

## Multi-Perspective Analysis

For complex problems, use multiple agents with different focuses:

```markdown
# Example: Security Review
Agent 1 (Security Focus): Check for vulnerabilities
Agent 2 (Performance Focus): Identify bottlenecks
Agent 3 (Maintainability Focus): Review code structure
```

## Task Tool Best Practices

### Be Specific in Task Descriptions

```markdown
# WRONG: Vague
"Look at the auth code"

# CORRECT: Specific
"Analyze the authentication flow in backend/masterdata/auth.py. 
Check for:
1. JWT token validation
2. Session management
3. Permission checks
Return: List of security concerns with file:line references"
```

### Set Appropriate Scope

```markdown
# WRONG: Too broad
"Review the entire backend for security issues"

# CORRECT: Focused
"Review backend/api/v1/invoice/ endpoints for:
- Input validation
- Authorization checks
- SQL injection risks"
```

### Request Specific Output

```markdown
# Include what information to return
"...Return a markdown table with:
- File path
- Line number
- Issue description
- Severity (Critical/High/Medium/Low)
- Suggested fix"
```

## When NOT to Use Task Tool

Use direct tool calls instead when:
- Reading a specific known file
- Searching for a specific class/function name
- Simple grep/glob operations
- Tasks completable in 1-2 tool calls

```markdown
# DON'T use Task for simple lookups
Task: "Find where UserService is defined"

# DO use direct tools
Grep: pattern="class UserService" type="ts"
```

## Combining Results

After parallel tasks complete:
1. Synthesize findings from all agents
2. Identify overlapping concerns
3. Prioritize by impact
4. Present unified recommendations
