# Architecture (arc42)

Data_Base is a learning collection, not a software product. It has no application code and no
build system. It holds four kinds of content: SQL scripts (`DATA BASE/HR.sql`), a Docker Compose
file for MongoDB (`Docker/How to install mongo /MongoDB.yaml`), draw.io ER diagrams
(`ER Diagram/Draw With Questions/`) and course material (slides, documents, a lab task PDF).
Each folder stands alone. No file calls another file at run time.

The sections below follow the arc42 template, one file per section. The diagrams are in the
[C4 model](../03-c4-model/README.md) and the decisions are in the [ADR index](../04-adr/README.md).

## Sections

| § | Section | Summary for this repository |
|---|---------|-----------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | A hands-on learning collection; goals are security, usability and portability (inferred) |
| 2 | [Architecture constraints](02-architecture-constraints.md) | No code or manifest; MySQL-style SQL; pinned-by-nothing images; course context; no licence |
| 3 | [Context and scope](03-context-and-scope.md) | The learner and maintainer, with SQL server, Docker Engine, Docker Hub and draw.io outside |
| 4 | [Solution strategy](04-solution-strategy.md) | Plain files, one folder per topic, and the five ADR-recorded choices |
| 5 | [Building block view](05-building-block-view.md) | Four content folders plus the docs; contents of each |
| 6 | [Runtime view](06-runtime-view.md) | Loading the HR script, and starting MongoDB with mongo-express |
| 7 | [Deployment view](07-deployment-view.md) | Runs only on the learner's machine; the MongoDB stack is the only running part |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Environment-variable credentials, database constraints, no volume |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Table of the five ADRs |
| 10 | [Quality requirements](10-quality-requirements.md) | Four quality scenarios, with no measured targets |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Port exposure, missing volume, non-rerunnable SQL, lab mismatch and more |
| 12 | [Glossary](12-glossary.md) | Terms used in the docs and the files |

## Quick tour

For a 10-minute overview, read §1 (goals), §3 (context), §4 (strategy) and §5 (building blocks),
then the [C4 Level 2 page](../03-c4-model/02-container.md).

**Evidence:** `README.md`, `DATA BASE/HR.sql`, `Docker/How to install mongo /MongoDB.yaml`
