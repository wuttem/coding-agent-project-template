# Agentic Workspace

A multi-project workspace template designed for seamless development with AI assistants, specifically optimized for **Claude Code** and **Antigravity (Gemini)**.

---

## Quick Start

1. **Clone this workspace:**
   ```bash
   git clone <workspace-repo-url> agentic-workspace
   cd agentic-workspace
   ```
2. **Clone your projects:**
   Clone your target project repositories directly into the workspace root as subdirectories.
3. **Launch your AI Assistant:**
   Start your assistant (e.g., run `claude` or launch your Antigravity Gemini session) from the workspace root directory.

---

## Agentic Architecture Concepts

This workspace is structured around three key concepts that govern how AI assistants interact with your codebase: **Rules**, **Skills**, and **Agents**.

```
agentic-workspace/
├── .claude/
│   ├── rules/       # Rules: What the AI must always follow (prefixed with rule-*)
│   ├── skills/      # Skills: Invocable tools and tasks the AI can perform (prefixed with skill-*)
│   └── agents/      # Agents: Autonomous subagent roles (prefixed with agent-*)
├── artifacts/       # Artifacts: Output directory for intermediate plans/logs
├── CLAUDE.md        # Workspace overview and project memory
└── AGENTS.md        # AI assistant general guidelines
```

### 1. Rules (`.claude/rules/`)
* **What they are:** Guidelines, coding standards, and guardrails for the codebase.
* **How they work:** AI assistants automatically read and apply these files at the beginning of a session or when working on relevant files.
* **Why we have them:** They enforce system constraints (e.g., coding styles, security guidelines, or requiring user approval before modifying files) without needing constant human instruction.

### 2. Skills (`.claude/skills/`)
* **What they are:** Automated task definitions and toolkits.
* **How they work:** Each skill directory contains a `SKILL.md` file with a YAML frontmatter header defining the skill name, description, and execution contract. Skills can be invoked directly by the user or run by agents.
* **Why we have them:** They encapsulate common developer tasks (such as code reviews, codebase research, or build error fixing) into reusable, optimized prompts and procedures.

### 3. Agents (`.claude/agents/`)
* **What they are:** Specialized AI persona configurations.
* **How they work:** Agents are defined as markdown profiles (e.g., planning, implementation, research, review). Under the coordination of an orchestrator pipeline, these agents execute their specific phases of the development cycle.
* **Why we have them:** Complex tasks are too large for a single prompt or AI session. By dividing labor among specialized agents (e.g., a "research agent" gathers context, a "planning agent" designs the fix, an "implementation agent" writes the code), the workspace achieves higher accuracy and quality.

---

## How the AI Interacts with the Project

When you launch an AI assistant in this workspace:
1. **Context Loading:** The assistant automatically reads `CLAUDE.md` and the rules in `.claude/rules/` to understand the codebase rules and layout.
2. **Execution:**
   * **For simple tasks:** The assistant performs direct file reads, search queries, and code edits, adhering strictly to the active rules.
   * **For complex tasks:** You can trigger the orchestrator pipeline (using the `skill-orchestrator-pipeline` skill). The pipeline will spin up separate subagents from `.claude/agents/` to refine the backlog, research the code, write an implementation plan, execute changes, run tests, and review code.
3. **Artifact Persistence:** Intermediate outputs, research notes, and plans are saved in the `artifacts/` folder. This keeps the assistant's memory persistent across restarts and maintains a clear audit trail.

---

## Setup & Connections

To unlock the full capabilities of your AI assistant, configure your Model Context Protocol (MCP) servers in `.mcp.json` at the root of the workspace.

The pre-packaged configuration template includes:
* **Context7:** Connects to `https://mcp.context7.com/mcp` to resolve library details and retrieve documentation.
* **Playwright:** Uses `npx @playwright/mcp@latest` to enable automated browser testing.

You can extend this configuration by adding server definitions to `.mcp.json` (or `.mcp.local.json` to prevent committing local settings or secrets).
