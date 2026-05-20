# Pipeline Artifact Schema

Required sections and content for each pipeline artifact type.

## 01-issue.md (agent-backlog)

**Required sections:**

- **Title** – Issue title
- **Issue ID** – e.g. ISSUE-123
- **Description** – Full issue description (markdown)
- **Acceptance Criteria** – Bullet list or quoted from description
- **Labels** – Comma-separated labels
- **Milestone** – If set
- **Assignee** – If set

## 02-research.md (agent-research)

**Required sections:**

- **Summary** – 2–3 sentence summary of findings
- **Related Files** – List of file paths with short description of relevance
- **Dependencies** – Services, modules, or packages that are affected or required
- **Similar Implementations** – References to similar features in the codebase
- **Patterns Found** – Conventions or patterns to follow
- **Library / Docs Notes** – Any Context7 or external doc references used

## 03-plan.md (agent-planning)

**Required sections:**

- **Overview** – 2–3 sentence summary of what will be built
- **Requirements** – Bullet list from issue and clarifications
- **Affected Files** – List of paths with planned change description
- **Implementation Phases** – Numbered phases with steps (action, why, risk)
- **Testing Strategy** – Unit, integration, E2E as applicable
- **Risks and Mitigations** – Key risks and how they are addressed
- **Out of Scope** – What is explicitly not included

## 04-implementation.md (agent-implementation)

**Required sections:**

- **Branch** – Feature branch name (e.g. ISSUE-123-short-description)
- **Files Changed** – List of paths with brief summary of change
- **Summary** – Short description of what was implemented
- **Deviations from Plan** – Any changes from 03-plan with reason

## 05-tests.md (agent-testing)

**Required sections:**

- **Test Files Created** – List of paths
- **Test Types** – Unit / integration / E2E and what is covered
- **Test Results** – Pass/fail summary or command output summary
- **Coverage Notes** – Any coverage gaps or follow-ups

## 06-review.md (agent-review)

**Required sections:**

- **Verdict** – APPROVED or BLOCKED
- **Security** – Summary and any CRITICAL/HIGH findings
- **Quality** – Summary and any HIGH/MEDIUM findings
- **Acceptance Criteria Check** – Whether each criterion is met
- **Issues to Fix** – If BLOCKED, list of fixes for implementation agent
- **Summary Table** – Severity counts (CRITICAL, HIGH, MEDIUM, LOW)

## pipeline-state.md (skill-orchestrator-pipeline)

**Required sections:**

- **Issue ID** – Same as run directory
- **Current Step** – One of: backlog, research, planning, implementation, testing, review, complete, failed
- **Review Loop Count** – Number of times review has looped back (0, 1, 2)
- **Last Updated** – ISO 8601 timestamp
- **Next Agent** – Which agent should run next (or empty if complete/failed)
