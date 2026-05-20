# Codebase Research Patterns

Heuristics and patterns for systematic codebase exploration.

## Search Strategy by Issue Type

### Feature (new capability)

1. Find the nearest existing area (e.g. same app, same module)
2. Locate routing, permissions, and API surface for that area
3. Find similar features and copy their structure (components, services, tests)
4. Identify shared types, constants, and error handling

### Bug fix

1. Reproduce: identify code path from user action to backend
2. Locate validation, state updates, or API calls on that path
3. Find tests that already cover that path; add or adjust for the fix
4. Check for the same pattern elsewhere (similar bugs)

### API or integration

1. Find existing API client or service for that system
2. Locate config, env, and error handling for integrations
3. Check for rate limits, retries, and logging
4. Find tests (mocks, fixtures) for similar integrations

## Backend Exploration Checklist

- `*/models.py` – models and relations
- `*/views.py` or `*/views/*.py` – HTTP entry points
- `*/serializers.py` – request/response shape
- `*/services.py` or `*/logic/` – business logic
- `*/urls.py` or `*/api/` – URL routing
- `*/permissions.py` – access control
- `*/tests/` – existing test patterns

## Frontend Exploration Checklist

- `*/routing.module.ts` or `*routing*` – routes
- `*.component.ts` – components and templates
- `*.service.ts` – API and state
- `*guard*.ts` – route guards
- `*.module.ts` – feature boundaries and imports
- `*/integration/` or `*integration*.ts` – integration tests and mocks

## Dependency Chains

- **API call:** Component → Service → HTTP client → Backend URL
- **Permission:** Route guard → Auth service → Backend permission check
- **Data flow:** List/detail components → Resolver or service → API → Serializer → Model

Trace one path end-to-end before generalizing.

## Parallel Subagent Prompts

Examples of focused prompts for parallel explore subagents:

- "Search backend directories for where [concept] is created or updated. Return file paths and a one-line summary per file."
- "Search frontend directories for components or services that handle [user action]. Return file paths and a one-line summary."
- "Find tests that cover [feature or module]. List test files and what they cover."
- "Find similar implementation of [pattern], e.g. [example]. List files and how they relate."

Merge results into Related Files, Dependencies, and Similar Implementations in the research artifact.

## Output Sections (02-research.md)

| Section | Content |
|--------|---------|
| Summary | 2–3 sentences: what was found and what it implies for the issue |
| Related Files | Paths with short relevance note |
| Dependencies | Services, modules, packages, external APIs |
| Similar Implementations | References to copy or adapt |
| Patterns Found | Conventions, naming, structure to follow |
| Library / Docs Notes | Context7 or external doc references |
