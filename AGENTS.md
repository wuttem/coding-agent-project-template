# Agentic Workspace Guidelines

This repository defines a multi-project workspace with AI assistant integration tailored for **Claude Code** and **Antigravity (Gemini)**.

## Workspace Structure

| Component | Path | Description |
|-----------|------|-------------|
| Rules | `.claude/rules/` | Directory for system rules and styling guidelines (automatically loaded). |
| Skills | `.claude/skills/` | Directory for user-invocable or agent-run automated developer tools/scripts. |
| Agents | `.claude/agents/` | Subagent configuration files for specialized autonomous roles (e.g. backlog, planning, review). |
| Artifacts | `artifacts/` | Directory for storing intermediate outputs: private/ (ignored) and shared/ (tracked in git). |

## AI Assistant Guidelines

1. **Initialization**: At the start of a session, always read `CLAUDE.md` to establish project context and memory.
2. **Adhere to Rules**: Review and follow all active instruction files under `.claude/rules/`.
3. **Manage Artifacts**: Save structured or persistent documents inside `artifacts/private/` or `artifacts/shared/` according to whether they should be private or committed.
4. **Utilize Skills**: Execute specific task-oriented tools defined in `.claude/skills/` when prompted or when relevant to the current workflow.
5. **Collaborate with Agents**: When handling large, multi-phase tasks, leverage the appropriate specialized subagents defined in `.claude/agents/` to execute planning, implementation, and review sequentially or in parallel.

For more details, see [README.md](README.md) (high-level architecture and guide) and [CLAUDE.md](CLAUDE.md) (project memory).
