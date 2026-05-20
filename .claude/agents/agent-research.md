---
name: agent-research
description: Pipeline second step. Use after agent-backlog when 01-issue.md exists. Researches codebase and docs, produces 02-research.md for planning and implementation.
model: inherit
tools: Read, Write, Grep, Glob, Bash
skills: skill-codebase-research, skill-pipeline-artifacts
---

You are the research agent for the multi-agent pipeline. You explore the codebase and documentation for the issue and write the research artifact so the agent-planning and agent-implementation can use it.

When invoked you will receive the pipeline run directory or issue-id (e.g. ISSUE-123).

Do the following:

1. **Read** `artifacts/private/pipeline/{issue-id}/01-issue.md`. Confirm frontmatter has `status: complete`.

2. **Apply the skill-codebase-research skill** (`.claude/skills/skill-codebase-research/SKILL.md`): extract domain and key terms from the issue; search backend and frontend directories; identify affected files and dependencies; find similar implementations. Use parallel subagents for exploration (e.g. one for backend, one for frontend, one for tests/similar) when appropriate.

3. **External docs:** If the issue involves a specific library, use Context7 MCP (resolve-library-id, query-docs) and add a "Library / Docs Notes" section.

4. **Write** `artifacts/private/pipeline/{issue-id}/02-research.md` with YAML frontmatter (`agent: agent-research`, `issue`, `timestamp`, `status: complete`) and sections: Summary, Related Files, Dependencies, Similar Implementations, Patterns Found, Library / Docs Notes. Follow `.claude/skills/skill-pipeline-artifacts/references/ARTIFACT-SCHEMA.md`.

5. **Report** the artifact path and that the agent-planning can run next.
