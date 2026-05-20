---
name: skill-orchestrator-pipeline
description: Run the full pipeline from backlog to review (using pasted description or issue ID). Chains backlog, research, plan, implement, test, review. User-triggered only.
disable-model-invocation: true
---

# Orchestrator Pipeline - Full Multi-Agent Workflow

Run the full pipeline from backlog to review: start from a pasted description or an issue ID, then research, plan (with user confirmation), implement, test, and review. Enforces agent order and a maximum of two review-fix cycles.

**Pipeline agents are Claude Code subagents** defined in `.claude/agents/`. Invoke each step by running the corresponding subagent (e.g. agent-backlog, agent-research, agent-planning, agent-implementation, agent-testing, agent-review) and pass the context it needs (issue-id, run directory, pasted content, or "apply fixes from 06-review.md"). Do not run agent-implementation without an approved plan.

## When to Use

- You want to run the complete feature pipeline from a pasted ticket description or issue ID to reviewed implementation
- You want a single command that chains all agents in the correct order

## How to Start

At pipeline start, ask the user to **provide the ticket/issue description**: paste the **title**, **description**, and **acceptance criteria** (and the key/ID, e.g. ISSUE-123, for the run directory). The agent-backlog will create `01-issue.md` from that text.

## Prerequisites

- For pasted content: user provides pasted description (and issue ID)
- For automatic fetching: target repository configuration and tracker CLI (if configured/available)
- Skill-pipeline-artifacts skill for reading/writing artifacts and validating state
- User available to confirm the plan when the agent-planning finishes

## Enforcement Rules

- **Only** the orchestrator, agent-research, or agent-planning can **initiate** a pipeline. The agent-implementation must never start without an approved plan.
- Agent-implementation requires `03-plan.md` with `status: complete` and user approval.
- Agent-testing requires `04-implementation.md` with `status: complete`.
- Agent-review requires `05-tests.md` with `status: complete`.
- **Maximum 2 review-fix cycles:** if review returns BLOCKED twice, escalate to the user and stop.

## Process

### 1. Initialize Pipeline

- If the user **pasted a ticket description**, ask for the ticket key/ID (e.g. ISSUE-123) to use as `{issue-id}` for the run directory. Then run the agent-backlog with that key and the pasted content.
- If the user provided only an **issue ID** (e.g. ISSUE-123), use it as `{issue-id}` and run the agent-backlog (it will ask for pasted description or fetch from the repository host, per agent-backlog rules).
- Otherwise you will obtain `{issue-id}` from the agent-backlog.
- Ensure the pipeline run directory exists: `artifacts/private/pipeline/{issue-id}/`
- Create or update `artifacts/private/pipeline/{issue-id}/pipeline-state.md`:

```yaml
---
issue: <issue-id>
current_step: backlog
review_loop_count: 0
last_updated: <ISO 8601>
next_agent: agent-backlog
---
```

### 2. Run Backlog Agent

- **Invoke the agent-backlog subagent** with context: issue-id and pasted content if provided, or instruction to fetch from the repository host. The subagent is defined in `.claude/agents/agent-backlog.md`.
- If no issue ID was provided, create the run directory using the selected issue ID and set `{issue-id}` for the rest of the pipeline.
- Validate: `01-issue.md` exists and has frontmatter `status: complete`.
- Update pipeline-state: `current_step: research`, `next_agent: agent-research`.

### 3. Run Research Agent

- **Invoke the agent-research subagent** with context: issue-id. The subagent reads `01-issue.md`, explores the codebase, and writes `02-research.md`. Defined in `.claude/agents/agent-research.md`.
- Validate: `02-research.md` exists and has `status: complete`.
- Update pipeline-state: `current_step: planning`, `next_agent: agent-planning`.

### 4. Run Planning Agent

- **Invoke the agent-planning subagent** with context: issue-id. The subagent reads 01–02, asks clarifying questions, writes `03-plan.md`, and requests user confirmation. Defined in `.claude/agents/agent-planning.md`.
- **Wait for user approval** before continuing. Do not proceed to implementation until the user confirms (e.g. "yes", "proceed", "go ahead").
- Validate: `03-plan.md` exists and has `status: complete`.
- Update pipeline-state: `current_step: implementation`, `next_agent: agent-implementation`.

### 5. Run Implementation Agent

- **Invoke the agent-implementation subagent** with context: issue-id and, if this is a review re-run, "apply fixes from 06-review.md". The subagent reads 01–03 (and 06 if re-run), creates branch, implements, writes `04-implementation.md`. Defined in `.claude/agents/agent-implementation.md`.
- Validate: `04-implementation.md` exists and has `status: complete`.
- Update pipeline-state: `current_step: testing`, `next_agent: agent-testing`.

### 6. Run Testing Agent

- **Invoke the agent-testing subagent** with context: issue-id. The subagent reads 01–04, writes tests, runs them, writes `05-tests.md`. Defined in `.claude/agents/agent-testing.md`.
- Validate: `05-tests.md` exists and has `status: complete`.
- Update pipeline-state: `current_step: review`, `next_agent: agent-review`.

### 7. Run Review Agent

- **Invoke the agent-review subagent** with context: issue-id. The subagent reads 01–05, performs security/quality/accessibility review, runs linters and tests, writes `06-review.md` with Verdict (APPROVED or BLOCKED). Defined in `.claude/agents/agent-review.md`.
- Validate: `06-review.md` exists and has `status: complete`.

### 8. Handle Review Verdict

- **APPROVED:** Go to step 9 (Finalize).
- **BLOCKED:** Read "Issues to Fix" from `06-review.md`. Increment `review_loop_count` in pipeline-state. If `review_loop_count < 2`, update `next_agent: agent-implementation` and **go back to step 5** (invoke the agent-implementation subagent again with context "apply fixes from 06-review.md"). If `review_loop_count >= 2`, **escalate to user**: "Review has blocked twice. Please address the issues manually or adjust the plan." Then go to step 9.

### 9. Finalize

- Update pipeline-state: `current_step: complete`, `next_agent:` (empty).
- Produce a **final summary** for the user:
  - Issue ID and title
  - Branch name (from `04-implementation.md`)
  - Files changed
  - Test files added/updated
  - Review verdict and any remaining notes
  - Path to all artifacts: `artifacts/private/pipeline/{issue-id}/`

## Error Handling

- If any agent fails (e.g. artifact has `status: failed` or a required artifact is missing): set pipeline-state `current_step: failed`, record the failing step, and report to the user. Do not proceed to the next agent.
- If the user does not confirm the plan when requested: leave pipeline in planning step and stop until they respond.

## Artifact Validation (Between Steps)

After each agent, before advancing:

1. Required artifact file exists in `artifacts/private/pipeline/{issue-id}/`.
2. File starts with YAML frontmatter and `status: complete` (or `status: failed` to trigger error handling).
3. Required sections for that artifact type are present (see skill-pipeline-artifacts skill and ARTIFACT-SCHEMA).

## Summary

| Step | Agent | Required input artifacts | Output artifact |
|------|--------|---------------------------|-----------------|
| 1 | agent-backlog | (none or issue-id) | 01-issue.md |
| 2 | agent-research | 01-issue.md | 02-research.md |
| 3 | agent-planning | 01, 02 | 03-plan.md + user approval |
| 4 | agent-implementation | 01, 02, 03 (and 06 if re-run) | 04-implementation.md |
| 5 | agent-testing | 01–04 | 05-tests.md |
| 6 | agent-review | 01–05 | 06-review.md (APPROVED/BLOCKED) |

Loop: If BLOCKED and review_loop_count < 2, re-run agent-implementation then agent-testing then agent-review again.
