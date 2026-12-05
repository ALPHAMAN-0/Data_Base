# Architecture Decision Records

This folder records the significant technical decisions of the Data_Base repository in the
[MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-sql-practice-as-plain-sql-scripts.md) | SQL practice as plain SQL scripts | accepted | 2025-06-29 |
| [0003](0003-run-mongodb-with-docker-compose.md) | Run MongoDB with Docker Compose | accepted | 2025-04-02 |
| [0004](0004-credentials-from-gitignored-env-file.md) | Credentials from a gitignored env file | accepted | 2026-11-25 |
| [0005](0005-er-diagrams-as-drawio-files.md) | ER diagrams as draw.io files | accepted | 2025-04-02 |

ADRs 0002 to 0005 were backfilled from the code. Their dates are the first git commit that added
the file that shows the decision. The reasoning behind them was not recorded.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed` and commit it with the code change (or open a pull request
   with the code change).
3. Set `status: accepted` when the change is merged. Add a row to this table and to
   [arc42 section 9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to
   `superseded by ADR-NNNN`. Do not edit the old ADR's content.
