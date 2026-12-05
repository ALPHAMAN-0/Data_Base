# Requirements Traceability Matrix

The requirements below come from the README (what the repository offers a learner) and from the
code and config files (behaviour that the files clearly implement, marked `Inferred from code`).
The repository has no issues, no requirements document and no automated tests. Traced against
commit `a68ecdf` on 2026-12-06. Nothing was run: each status comes from reading the files.

**Status legend:** `Implemented` (code exists and does what the requirement says) ·
`Partial` (some of it exists) · `Not implemented` (stated but missing in code) ·
`Unverified` (code exists, but reading it cannot tell whether it works) · `Removed`
(dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Provide an HR sample schema with 7 tables and sample rows as one SQL script | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0002](../04-adr/0002-sql-practice-as-plain-sql-scripts.md), [C4 L4](../03-c4-model/04-code.md) | `DATA BASE/HR.sql` | None (no automated test) | Implemented |
| FR-02 | Load the HR script into Oracle XE, MySQL or PostgreSQL | `README.md` | [§2](../02-arc42/02-architecture-constraints.md), [§11](../02-arc42/11-risks-and-technical-debt.md), [ADR-0002](../04-adr/0002-sql-practice-as-plain-sql-scripts.md) | `DATA BASE/HR.sql` | None (no automated test) | Partial |
| FR-03 | Provide course slides, lab documents and an SQL lab task | `README.md` | [§5](../02-arc42/05-building-block-view.md) | `DATA BASE/AIUB Course/`, `DATA BASE/Task/` | None (no automated test) | Implemented |
| FR-04 | Provide two ER diagram practice files | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-er-diagrams-as-drawio-files.md) | `ER Diagram/Draw With Questions/Ecommarce.drawio`, `ER Diagram/Draw With Questions/Cricket Club DataBase.drawio` | None (no automated test) | Implemented |
| FR-05 | Provide a Docker commands cheat sheet | `README.md` | [§5](../02-arc42/05-building-block-view.md) | `Docker/Docker.md` | None (no automated test) | Implemented |
| FR-06 | Start a MongoDB server from one Docker Compose command | `README.md` | [§7](../02-arc42/07-deployment-view.md), [ADR-0003](../04-adr/0003-run-mongodb-with-docker-compose.md), [C4 deployment](../03-c4-model/05-deployment.md) | `Docker/How to install mongo /MongoDB.yaml` | None (no automated test) | Implemented |
| FR-07 | Provide a web admin UI for the MongoDB server | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-run-mongodb-with-docker-compose.md) | `Docker/How to install mongo /MongoDB.yaml` | None (no automated test) | Implemented |
| FR-08 | Read the MongoDB credentials from a local env file copied from the example | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0004](../04-adr/0004-credentials-from-gitignored-env-file.md) | `Docker/How to install mongo /.env.example`, `Docker/How to install mongo /MongoDB.yaml` | None (no automated test) | Implemented |
| FR-09 | Stop the MongoDB stack with one Compose command | `Docker/Docker.md` | [§7](../02-arc42/07-deployment-view.md) | `Docker/How to install mongo /MongoDB.yaml` | None (no automated test) | Partial |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Real credentials are kept out of git | `Docker/How to install mongo /.env.example` | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0004](../04-adr/0004-credentials-from-gitignored-env-file.md) | `.gitignore`, `Docker/How to install mongo /.env.example` | None (no automated test) | Implemented |
| NFR-02 | The MongoDB stack refuses to start when a credential is missing | Inferred from code | [§10](../02-arc42/10-quality-requirements.md) (QS-04), [ADR-0004](../04-adr/0004-credentials-from-gitignored-env-file.md) | `Docker/How to install mongo /MongoDB.yaml` | None (no automated test) | Implemented |
| NFR-03 | Both MongoDB services restart after a failure or a Docker restart, unless stopped by the user | Inferred from code | [§7](../02-arc42/07-deployment-view.md) | `Docker/How to install mongo /MongoDB.yaml` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 12 (9 FR, 3 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 10 / 2 / 0 / 0 / 0 |

## Gaps

- **No automated test:** all 12 requirements. The repository has no test files and no test configuration.
- **Partial:** FR-02. The HR script uses `CREATE DATABASE` and `USE`, which may not run on Oracle XE or PostgreSQL as written (inferred). The Oracle-XE resource is a one-line file with no setup steps.
- **Partial:** FR-09. The Compose file stops with `down`, but the cheat sheet has the command misspelled (`docker compse`, `ymal`).
- **Lab task mismatch:** the SQL lab task PDF (`DATA BASE/Task/`) asks queries on employee 107. The HR script has employees 1 to 50. No mapping between them exists.
- **Data not kept:** no requirement covers data kept between container restarts. The Compose file declares no volume (see [§11](../02-arc42/11-risks-and-technical-debt.md), risk 2).
- **Exposure not stated:** no requirement covers which network interfaces the published ports use. The file binds them to all host interfaces (see [§11](../02-arc42/11-risks-and-technical-debt.md), risk 1).
