# Workspace Structure

This is a general-purpose **multi-project workspace** designed to support AI integration with **Claude Code** and **Antigravity (Gemini)**.

## Workspace Layout

The workspace root is used solely for managing global AI guidelines, rules, agents, skills, and caching/artifacts, while individual projects are placed in subdirectories:

```
agentic-workspace/                 # Workspace root (Git repo for AI config)
├── .claude/
│   ├── rules/                     # AI rules (prefixed with rule-*, always applied)
│   ├── skills/                    # Invocable skills (prefixed with skill-*)
│   └── agents/                    # Autonomous pipeline agents (prefixed with agent-*)
├── artifacts/
│   ├── private/                   # Generated artifacts (ignored from git)
│   └── shared/                    # Shared artifacts (tracked in git)
├── .claudeignore                  # Claude Code index ignore patterns
├── .gitignore                     # Git ignore patterns
├── .mcp.json                      # MCP server configuration
├── AGENTS.md                      # AI assistant general guidelines
├── CLAUDE.md                      # AI project memory (workspace overview)
├── README.md                      # Human guide to the workspace
└── <project-subdirectories>/     # Actual project repositories (e.g. backend, frontend)
```

## Git Repository Separation

If your workspace contains **multiple independent git repositories** (e.g., the workspace root config repo and separate project repos cloned in subdirectories):

1. **Separate Commit Histories**: Changes in a project subdirectory belong to that project's git repository. Workspace-level config changes belong to the workspace repository.
2. **Working Directory Awareness**: Before running git commands (like `git status`, `git add`, `git commit`, `git push`), make sure you are in the correct repository's directory.
3. **Branch Alignment**: Workspace and project repositories may be on different branches. Do not assume they are synced automatically.
4. **Pull/Merge Requests**: Always run branch push or pull/merge request commands within the specific subdirectory of the repository you are targeting.

### Checking Status
```bash
# Check status of workspace root
git status

# Check status of a sub-project (e.g., project-a)
git -C project-a status
```

### Common Mistakes to Avoid
- ❌ Committing project code changes to the workspace repository.
- ❌ Running `git add .` from the workspace root (which may accidentally stage untracked files in the workspace instead of the sub-repo).
- ❌ Creating pull or merge requests in the wrong repository.
