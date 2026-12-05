# 4. Solution strategy

This section gives the main choices that shape the repository and links each one to its ADR.

The repository keeps each kind of practice material in its own folder. It uses plain files and
standard tools. It has no build step.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Record decisions where the code is | Markdown records in `docs/04-adr/`, MADR 4.0 format | [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |
| Give the learner an HR schema with no tooling | One plain SQL script, run by hand in a SQL client | [ADR-0002](../04-adr/0002-sql-practice-as-plain-sql-scripts.md) |
| Start MongoDB and its UI with one command | Docker Compose file with the official images | [ADR-0003](../04-adr/0003-run-mongodb-with-docker-compose.md) |
| Keep passwords out of git (quality goal 1) | Four environment variables, read from a local `.env` that git ignores | [ADR-0004](../04-adr/0004-credentials-from-gitignored-env-file.md) |
| Let the learner edit ER models in a free tool | draw.io files kept in the repository | [ADR-0005](../04-adr/0005-er-diagrams-as-drawio-files.md) |
| Keep each topic separate (no shared code) | One folder per topic, and no file calls another at run time | Not recorded as an ADR: the layout is visible from the folder tree (see [section 5](05-building-block-view.md)) |
| Reproducible setup (quality goal 3) | Same Compose file and same env example on every machine | [ADR-0003](../04-adr/0003-run-mongodb-with-docker-compose.md), [ADR-0004](../04-adr/0004-credentials-from-gitignored-env-file.md) |

Quality goals that drive these choices are in [section 1](01-introduction-and-goals.md).

**Evidence:** `docs/04-adr/`, `DATA BASE/HR.sql`, `Docker/How to install mongo /MongoDB.yaml`, `.gitignore`
