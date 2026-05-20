---
name: skill-pipeline-artifacts
description: Standardized artifact format for inter-agent communication in the multi-agent pipeline. Use when reading or writing pipeline artifacts between agents.
user-invocable: false
---

# Pipeline Artifacts

Standardized artifact format for the multi-agent workflow pipeline. All agents read previous artifacts and write their output artifact for the next agent.

## When to Use

- Running or implementing any pipeline agent (agent-backlog, agent-research, agent-planning, agent-implementation, agent-testing, agent-review)
- Reading artifacts produced by a previous agent
- Writing an artifact for the next agent
- Validating pipeline state or artifact completeness

## Instructions

### 1. Pipeline Run Directory

All artifacts for a single pipeline run live under:

```
artifacts/private/pipeline/{issue-id}/
```

`{issue-id}` is the unique issue/ticket identifier (e.g. `ISSUE-123`). Create this directory at the start of a pipeline run if it does not exist.

### 2. Artifact File Naming

| File | Produced By | Consumed By |
|------|-------------|-------------|
| `01-issue.md` | agent-backlog | agent-research, agent-planning, agent-implementation, agent-testing, agent-review |
| `02-research.md` | agent-research | agent-planning, agent-implementation, agent-testing, agent-review |
| `03-plan.md` | agent-planning | agent-implementation, agent-testing, agent-review |
| `04-implementation.md` | agent-implementation | agent-testing, agent-review |
| `05-tests.md` | agent-testing | agent-review |
| `06-review.md` | agent-review | orchestrator |
| `pipeline-state.md` | skill-orchestrator-pipeline | orchestrator only |

### 3. Standard Artifact Header

Every artifact file MUST start with YAML frontmatter:

```yaml
---
agent: <agent-name>
issue: <issue-id>
timestamp: <ISO 8601>
status: complete
---
```

- `agent`: One of `agent-backlog`, `agent-research`, `agent-planning`, `agent-implementation`, `agent-testing`, `agent-review`, `skill-orchestrator-pipeline`
- `issue`: Same as the run directory name (e.g. ISSUE-123)
- `timestamp`: ISO 8601 (e.g. 2026-02-09T14:30:00Z)
- `status`: `complete` or `failed`

### 4. Reading Previous Artifacts

Before running, an agent MUST read all artifacts it depends on from the pipeline run directory. Use the Read tool with path `artifacts/private/pipeline/{issue-id}/{filename}`. Verify the file exists and has valid frontmatter with `status: complete` before proceeding.

### 5. Writing Artifacts

After completing work, write the artifact to the pipeline run directory. Use the Write tool. Include the standard header and the required sections for that artifact type as defined in [ARTIFACT-SCHEMA.md](references/ARTIFACT-SCHEMA.md).

### 6. Validation Rules

- Implementation agent MUST NOT run without `03-plan.md` present and complete.
- Testing agent MUST NOT run without `04-implementation.md` present and complete.
- Review agent MUST NOT run without `05-tests.md` present and complete.
- If any required artifact is missing or has `status: failed`, do not proceed; report to the orchestrator or user.

## Output Format

When writing an artifact, follow the schema for that artifact type. See [ARTIFACT-SCHEMA.md](references/ARTIFACT-SCHEMA.md) for required sections per artifact.
