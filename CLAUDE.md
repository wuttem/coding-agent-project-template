# Agentic Workspace Memory

General-purpose multi-project workspace with AI assistant integration.

## Workspace Structure

- **`.claude/rules/`** — Rules and conventions automatically applied to AI interactions (e.g. `rule-coding-style.md`, `rule-workspace-structure.md`).
- **`.claude/skills/`** — Invocable automated developer tools/scripts (e.g., `skill-codebase-research`, `skill-security-review`).
- **`.claude/agents/`** — Subagent configurations for specialized pipeline roles (e.g., `agent-backlog`, `agent-planning`).
- **`artifacts/`** — Workspace output directories: `artifacts/private/` (gitignored, for draft/local plans) and `artifacts/shared/` (tracked in git).

## Multi-Repository Best Practices

If managing multiple git repositories in subfolders (e.g., separate frontend/backend project repositories):
- **Directory Scope**: Always execute commands from the specific subdirectory of the target repository (e.g., from a subproject folder to run its tests or git operations).
- **Rule Hierarchy**: Subprojects may contain their own localized `CLAUDE.md` file defining their specific tech stack, build scripts, and test commands. The AI assistant loads the root `CLAUDE.md` at workspace startup, but will prioritize local subproject guidelines when operating within those subdirectories.

## Guidelines

1. **Follow Rules**: Adhere to instructions under `.claude/rules/` during all file modifications and command executions.
2. **Artifact Lifecycle**: Before creating persistent documents, decide if they belong in `artifacts/private/` or `artifacts/shared/`.
3. **Execute Skills**: Utilize invocable commands from `.claude/skills/` (such as `skill-code-review`, `skill-plan`) to automate standard operations.

## Key Workflows

- **Autonomous Pipeline**: Use `skill-orchestrator-pipeline` to run the end-to-end task cycle: backlog refinement → research → planning → implementation → testing → review.
- **Role delegation**: Run specialized subagents (e.g., agent-research, agent-planning, agent-review) to perform targeted tasks sequentially or in parallel.

## Memory System

- **Global Memory**: This file (`CLAUDE.md`) and `.claude/rules/rule-*.md` act as global project memory loaded automatically at session start.
- **Local Memory**: Use `CLAUDE.local.md` (gitignored) for storing local settings, test configurations, or preferences.
