# 2. Architecture constraints

## Technical constraints

| Constraint | Source |
|------------|--------|
| No application code and no build or package manifest | Repository tree (no package.json, go.mod, pyproject.toml or Cargo.toml) |
| SQL script uses `CREATE DATABASE` and `USE`, which is MySQL-style syntax (inferred) | `DATA BASE/HR.sql` |
| README lists Oracle XE, MySQL or PostgreSQL as the target database | `README.md` (Prerequisites) |
| Docker Compose file uses the `version: '3.8'` key and needs Docker Compose | `Docker/How to install mongo /MongoDB.yaml` |
| MongoDB and mongo-express images have no version tag | `Docker/How to install mongo /MongoDB.yaml` |
| Local use only. The stack binds to host ports 28017 and 8081 | `Docker/How to install mongo /MongoDB.yaml` |

## Organisational constraints

- The lab task and the slides come from a university course (folder `DATA BASE/AIUB Course/`).
  Course material is kept as delivered.
- The repository has no LICENSE file. Reuse rights for the content are not stated.

## Conventions

- Top-level folders use Title Case, and some have spaces (`DATA BASE`, `ER Diagram`).
- The Compose file uses the `.yaml` extension.
- Secrets are read from environment variables. The example file is `Docker/How to install mongo /.env.example`.
- SQL keywords are written in upper case in `DATA BASE/HR.sql`.
