# Performance - Context & Task Management

## Context Window Management

### Awareness

The context window is shared between:
- System prompts and rules
- Conversation history
- Tool results and file contents
- Your responses

### Best Practices

**Avoid reading entire large files:**
```markdown
# WRONG: Read entire 2000-line file
Read file.ts (all lines)

# CORRECT: Read specific sections
Read file.ts lines 100-150 (the function I need)
```

**Use targeted searches:**
```markdown
# WRONG: Broad search returning many results
Grep: "function" in entire codebase

# CORRECT: Specific search
Grep: "processInvoice" in backend/transaction/
```

**Summarize when reporting:**
```markdown
# WRONG: Dump entire file contents in response
"Here's the full 500-line file..."

# CORRECT: Summarize key findings
"The file has 3 main functions:
1. processInvoice (line 45) - handles...
2. validateData (line 120) - checks..."
```

## Task Complexity Guidelines

### Simple Tasks (Direct Tool Calls)
- Single file edits
- Specific searches
- Known file reads
- Simple commands

### Medium Tasks (Sequential Tools)
- Multi-file changes with dependencies
- Debugging with investigation
- Refactoring single components

### Complex Tasks (Consider Subagents)
- Multi-component analysis
- Cross-cutting concerns
- Large-scale refactoring
- Security audits

## Efficient Investigation Patterns

### Start Narrow, Expand If Needed

```markdown
# Step 1: Check the obvious location
Read backend/transaction/invoice.py

# Step 2: If not found, search nearby
Glob: "invoice*.py" in backend/transaction/

# Step 3: If still not found, broader search
Grep: "class Invoice" in backend/
```

### Use Semantic Search for Exploration

```markdown
# When unsure where code lives
SemanticSearch: "How does invoice processing work?"
target: backend/

# Then follow up with specific reads
Read the files identified
```

## Avoiding Context Bloat

### Don't Read Unnecessary Files

Before reading a file, ask:
- Do I need the full file or just a section?
- Have I already read this file in this conversation?
- Can I get the answer from a search instead?

### Clean Up After Large Operations

After large file reads or searches:
- Summarize key findings
- Note specific line numbers for reference
- Don't re-read files unnecessarily

## Batch Operations

When making multiple similar changes:

```markdown
# EFFICIENT: Batch similar edits
"I'll update the import in these 5 files..."
[Make all 5 edits]

# INEFFICIENT: One at a time with verification
"Updating file 1... done. Now file 2... done..."
```

## Response Efficiency

Keep responses focused:
- Lead with the answer/action
- Include only relevant code snippets
- Use line references instead of full quotes
- Summarize large outputs
