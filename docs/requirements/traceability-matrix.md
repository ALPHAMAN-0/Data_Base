# Requirements traceability matrix

## Intro

Requirements come from two places. The README lists what the repository offers to a learner.
Other requirements are inferred from the code, and the source column says so.
The repository has no issues, no requirements document and no automated tests.

Status legend:

- **Implemented**: the files that deliver the requirement exist and match its description.
  Nothing was run. Checks were made by reading the files only.
- **Partial**: the files exist, but part of the requirement is not met or not confirmed.
- **Not implemented**: described in the docs but missing in the code.
- **Unverified**: cannot be decided by reading the files.

## Requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Provide an HR sample schema with 7 tables and sample rows as one SQL script | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0002](../adr/0002-sql-practice-as-plain-sql-scripts.md) | `DATA BASE/HR.sql` | None (no automated test) | Implemented |
| FR-02 | Load the HR script into Oracle XE, MySQL or PostgreSQL | `README.md` | [§2](../architecture/02-architecture-constraints.md), [ADR-0002](../adr/0002-sql-practice-as-plain-sql-scripts.md) | `DATA BASE/HR.sql` | None (no automated test) | Partial |
| FR-03 | Provide course slides, lab documents and an SQL lab task | `README.md` | [§5](../architecture/05-building-block-view.md) | `DATA BASE/AIUB Course/`, `DATA BASE/Task/` | None (no automated test) | Implemented |
| FR-04 | Provide two ER diagram practice files | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0005](../adr/0005-er-diagrams-as-drawio-files.md) | `ER Diagram/Draw With Questions/Ecommarce.drawio`, `ER Diagram/Draw With Questions/Cricket Club DataBase.drawio` | None (no automated test) | Implemented |
| FR-05 | Provide a Docker commands cheat sheet | `README.md` | [§5](../architecture/05-building-block-view.md) | `Docker/Docker.md` | None (no automated test) | Implemented |
| FR-06 | Start a MongoDB server from one Docker Compose command | `README.md` | [§7](../architecture/07-deployment-view.md), [ADR-0003](../adr/0003-run-mongodb-with-docker-compose.md) | `Docker/How to install mongo /MongoDB.yaml` | None (no automated test) | Implemented |
| FR-07 | Provide a web admin UI for the MongoDB server | Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-run-mongodb-with-docker-compose.md) | `Docker/How to install mongo /MongoDB.yaml` | None (no automated test) | Implemented |
| FR-08 | Read the MongoDB credentials from a local env file copied from the example | `README.md` | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0004](../adr/0004-credentials-from-gitignored-env-file.md) | `Docker/How to install mongo /.env.example`, `Docker/How to install mongo /MongoDB.yaml` | None (no automated test) | Implemented |
| NFR-01 | Real credentials are never committed to git | `Docker/How to install mongo /.env.example` | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0004](../adr/0004-credentials-from-gitignored-env-file.md) | `.gitignore` | None (no automated test) | Implemented |
| NFR-02 | The MongoDB stack refuses to start when a credential is missing | Inferred from code | [§10](../architecture/10-quality-requirements.md) (QS-04), [ADR-0004](../adr/0004-credentials-from-gitignored-env-file.md) | `Docker/How to install mongo /MongoDB.yaml` | None (no automated test) | Implemented |

## Coverage summary

- Requirements: 10 (8 functional, 2 non-functional).
- With automated tests: 0.
- Partial: 1 (FR-02).
- Not implemented: 0.
- Unverified: 0.

## Gaps

Requirements without tests:

- All 10 requirements (FR-01 to FR-08, NFR-01, NFR-02). The repository has no tests.

Documented features missing from the code or from the files:

- README lists the DATA BASE Oracle-XE folder as Oracle Express Edition setup materials. The path is a one-line file that reads `OracleXE 10g`. No setup steps exist. This affects FR-02.
- FR-02: the HR script uses `CREATE DATABASE` and `USE`. These may not run on Oracle XE or PostgreSQL as written (inferred). Not confirmed.
- The lab task PDF asks queries on an Oracle-style employee table. The HR script has different data. No mapping exists between them.
- The README gives no requirement for data kept between container restarts. The Compose file also keeps no data in a volume. This gap is listed in [section 11](../architecture/11-risks-and-technical-debt.md).
