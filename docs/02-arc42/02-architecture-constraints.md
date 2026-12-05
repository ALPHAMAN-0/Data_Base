# 2. Architecture constraints

This section lists the limits the repository works within: technical, organisational and the conventions it follows.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| No application code and no build or package manifest | Repository tree: no `package.json`, `go.mod`, `pyproject.toml` or `Cargo.toml` |
| The SQL script uses `CREATE DATABASE` and `USE`, which are MySQL-style statements (inferred) | `DATA BASE/HR.sql` lines 1 and 2 |
| The README lists Oracle XE, MySQL or PostgreSQL as the target databases | `README.md` (Prerequisites) |
| Docker Compose file uses the `version: '3.8'` key and needs Docker Compose | `Docker/How to install mongo /MongoDB.yaml` |
| `mongo` and `mongo-express` images have no version tag | `Docker/How to install mongo /MongoDB.yaml` |
| Host ports 28017 and 8081 are published without a host address, so they bind to all host interfaces (inferred from Compose defaults) | `Docker/How to install mongo /MongoDB.yaml` |
| Credentials come from four environment variables that Compose requires | `Docker/How to install mongo /MongoDB.yaml`, `Docker/How to install mongo /.env.example` |

## Organisational constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Course context: the slides and the lab task come from a university course | Folder `DATA BASE/AIUB Course/` and `DATA BASE/Task/` |
| No LICENSE file. Reuse rights for the content are not stated | `git ls-files` shows no licence file |
| The owner commits straight to `main` (no pull request rule is written in the repository) (inferred) | `git log` shows direct commits |

## Conventions

- Top-level folders use Title Case, and some have spaces (`DATA BASE`, `ER Diagram`). Some folder names have a trailing space in the path (`Docker/How to install mongo /`).
- The Compose file uses the `.yaml` extension and the name `MongoDB.yaml`.
- Secrets are read from environment variables. The example file is `Docker/How to install mongo /.env.example`.
- SQL keywords are written in upper case in `DATA BASE/HR.sql`.
- ADRs are numbered `NNNN-short-title.md` and follow MADR 4.0 (see [ADR index](../04-adr/README.md)).

**Evidence:** repository tree (`git ls-files`), `DATA BASE/HR.sql`, `Docker/How to install mongo /MongoDB.yaml`, `README.md`, `.gitignore`
