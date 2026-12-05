# 12. Glossary

This section defines the terms used in the docs and the files, sorted alphabetically.

| Term | Definition |
|------|------------|
| ADR | Architecture decision record: one file per significant decision. See the [ADR index](../04-adr/README.md). |
| arc42 | The architecture documentation template with 12 sections, used in this folder. |
| C4 model | A set of diagrams at four zoom levels (context, container, component, code), plus deployment. See the [C4 pages](../03-c4-model/README.md). |
| Container (C4) | A part that runs or stores data on its own, such as a script, a server or a file set. Not the same as a Docker container. |
| DDL | Data definition language: `CREATE` and `ALTER` statements, as in `DATA BASE/HR.sql`. |
| DML | Data manipulation language: `INSERT` statements, as in `DATA BASE/HR.sql`. |
| Docker Compose | Tool that starts several containers from one YAML file. Used by `Docker/How to install mongo /MongoDB.yaml`. |
| draw.io | Diagram editor. Its `.drawio` files are XML. |
| ER diagram | Entity-relationship diagram: entities, attributes and relationships. |
| Foreign key | A column that refers to a key in another table. Used in `DATA BASE/HR.sql`. |
| HR schema | The sample database with employees, departments, jobs and locations, in `DATA BASE/HR.sql`. |
| Learner | The person who uses the practice material. This is a role, not a named person. |
| MADR | Markdown Architectural Decision Records, the ADR format used in `docs/04-adr/`. |
| Maintainer | The person who keeps the repository current. This is a role. |
| Mermaid | Text syntax for diagrams that GitHub renders. Used by the docs in this repository. |
| mongo-express | Web admin UI for MongoDB, started by the Compose file. |
| MongoDB | Document database, started by the Compose file. |
| Oracle XE | Oracle Express Edition, a free Oracle database. Listed as a prerequisite in the README. |
| Primary key | A column or set of columns that identifies each row. |
| RTM | Requirements traceability matrix: requirement to design, code and test. See the [RTM](../05-rtm/README.md). |

**Evidence:** `DATA BASE/HR.sql`, `Docker/How to install mongo /MongoDB.yaml`, `README.md`
