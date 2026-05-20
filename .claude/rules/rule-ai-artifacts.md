# AI Rules for agentic-workspace

## Generated Artifacts

All generated artifacts (analysis reports, SQL queries, CSV exports, documentation, etc.) should be placed in the `artifacts/` directory.

**IMPORTANT:** Before creating any artifact, you MUST ask the user whether the artifact should be:
- **Private** (not committed to version control) - place in `artifacts/private/`
- **Shared** (committed to version control) - place in `artifacts/shared/`

**Examples of artifacts:**
- SQL query files (*.sql)
- CSV data exports (*.csv)
- Analysis reports (*.md that are generated, not project documentation)
- Generated charts or visualizations
- Temporary analysis outputs
- Query results

**Directory structure:**
```
artifacts/
  ├── private/           # Private artifacts (NOT committed to git)
  │   ├── analysis/      # Private analysis reports and findings
  │   ├── queries/       # Private SQL queries
  │   ├── exports/       # Private data exports (CSV, JSON, etc.)
  │   └── reports/       # Private generated reports
  └── shared/            # Shared artifacts (committed to git)
      ├── analysis/      # Shared analysis reports and findings
      ├── queries/       # Shared SQL queries
      ├── exports/       # Shared data exports (CSV, JSON, etc.)
      └── reports/       # Shared generated reports and documentation
```

**Note:** 
- The `artifacts/private/` directory is excluded from version control via `.gitignore`
- The `artifacts/shared/` directory IS tracked in version control
- Always confirm with the user before placing artifacts to determine if they should be private or shared
