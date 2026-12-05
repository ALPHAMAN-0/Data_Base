# 4. Solution strategy

The repository keeps each kind of practice material in its own folder. It uses plain files and
standard tools. It has no build step.

| Area | Choice | Why (inferred from the code) | ADR |
|------|--------|------------------------------|-----|
| Decision records | Nygard-style ADRs in `docs/adr/` | Keeps decisions next to the code | [ADR-0001](../adr/0001-record-architecture-decisions.md) |
| SQL practice | Plain `.sql` script, run by hand, no migration tool | One script builds and fills the HR sample schema | [ADR-0002](../adr/0002-sql-practice-as-plain-sql-scripts.md) |
| MongoDB | Docker Compose file with the official image | Starts a database with one command | [ADR-0003](../adr/0003-run-mongodb-with-docker-compose.md) |
| Secrets | Environment variables read from a local file that git ignores | Keeps passwords out of git | [ADR-0004](../adr/0004-credentials-from-gitignored-env-file.md) |
| ER design | draw.io files, kept in the repository | Editable in a free tool, no build needed | [ADR-0005](../adr/0005-er-diagrams-as-drawio-files.md) |
| Layout | One folder per topic, no shared code | Each topic is a separate practice area | (no ADR, see [section 5](05-building-block-view.md)) |

Quality goals that drive these choices are in [section 1](01-introduction-and-goals.md).
