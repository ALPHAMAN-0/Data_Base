# Data_Base documentation

Docs index for this repository. The repository is a learning collection. It holds SQL scripts,
a Docker Compose file for MongoDB, draw.io ER diagrams and course material.

## What each folder holds

| Folder | What it holds |
|--------|---------------|
| [architecture/](architecture/README.md) | arc42 architecture docs, sections 1 to 12 |
| [adr/](adr/README.md) | Architecture decision records (ADRs) and the ADR template |
| [requirements/](requirements/traceability-matrix.md) | Requirements traceability matrix (RTM) |

The repository root also has `ARCHITECTURE.md`, `CLAUDE.md` and README.md. These files existed
before this docs set. They are not changed by it.

## Docs as code

- Docs live in this repository, next to the code they describe.
- Docs are Markdown. Diagrams are Mermaid, so they render on GitHub.
- A change to docs goes in the same pull request as the code it describes.
- A new architectural decision gets a new ADR. Never rewrite an accepted ADR. Supersede it with
  a new ADR and update the status of the old one.
- The RTM gets a row for every new requirement.
