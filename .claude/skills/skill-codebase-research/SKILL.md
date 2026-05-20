---
name: skill-codebase-research
description: Systematic codebase exploration for feature or bug context. Use when researching an issue before planning or implementing.
user-invocable: false
---

# Codebase Research

Systematic methodology for exploring the codebase to gather context for an issue (feature or bug). Used by the Research Agent in the multi-agent pipeline.

## When to Use

- Researching a feature or bug before creating an implementation plan
- Finding related files, services, and patterns for a given issue
- Identifying similar past implementations to follow
- Discovering dependencies and affected areas

## Instructions

### 1. Start from the Issue

Read the issue artifact (`01-issue.md`) or the issue description. Extract:

- Feature or bug domain (e.g. database schema, API paths, user flows)
- Key terms: model names, API paths, component names
- Acceptance criteria and technical hints

Use these as search anchors for the codebase.

### 2. Search by Feature Area

Split exploration by layer:

**Backend / Business Logic:**

- Semantic search for business concepts (e.g. "Where is invoice status updated?")
- Grep for model names, view/controller names, URL patterns
- Look under source code directories, model definitions, view/controller files

**Frontend / UI Components:**

- Semantic search for UI flows (e.g. "Where is the date field edited?")
- Grep for component names, route paths, styling, features
- Look under frontend application and library directories

**Infrastructure & Configuration:**

- CI/CD pipelines, container files, and deployment configurations
- Feature flags, environment variables, shared configurations

### 3. Identify Affected Files and Dependencies

- Trace from entry points (API endpoint, page, menu) to underlying services and models
- Note database relations that might need queries or serializers
- List new files likely needed vs files to modify
- Check for shared utilities, guards, or permissions that apply

### 4. Find Similar Implementations

- Search for similar features (e.g. "another field that triggers validation on blur")
- Reuse patterns from existing tests, API clients, or components
- Note which modules are the best reference

### 5. Use Subagents for Parallel Exploration

When multiple independent questions can be answered in parallel:

- One subagent: backend/logic search (models, views, API)
- One subagent: frontend/UI search (components, routes, styles)
- One subagent: tests or similar flows

Give each subagent a clear, single objective and merge findings into one research artifact.

### 6. External Documentation

If the issue involves a specific library or API:

- Use documentation search tools (e.g., Context7 MCP) to resolve library details, setup, usage, or migration.
- Add a short "Library / Docs Notes" section in the research artifact with links or key snippets.

## Output Format

Produce research in the format required by the pipeline. See [RESEARCH-PATTERNS.md](references/RESEARCH-PATTERNS.md) and the pipeline artifact schema for `02-research.md`: Summary, Related Files, Dependencies, Similar Implementations, Patterns Found, Library/Docs Notes.
