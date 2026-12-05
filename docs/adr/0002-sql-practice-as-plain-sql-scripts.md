# ADR-0002: SQL practice as plain SQL scripts

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is
unknown.

## Context
The practice material is a sample HR database. A learner loads it once and then runs queries.
The README asks the learner to load the HR script into a database instance. The repository has
no build or migration tooling. Its only database file is `DATA BASE/HR.sql`, which creates the
database, the tables and the rows in one run.

## Decision
We keep SQL practice as plain `.sql` scripts. The learner runs them by hand in a SQL client.

## Alternatives Considered
### Alternative 1: Migration tool (for example Flyway or Liquibase)
- **Pros**: Tracks which changes ran. Can be run again safely.
- **Cons**: Adds a tool and config the learner must install.
- **Why not**: (inferred) The repository has no tool config. The material is for one-time loading.

### Alternative 2: Database container from a Compose file
- **Pros**: Same database on every machine.
- **Cons**: Needs Docker and a database image. Not used for the SQL material.
- **Why not**: (inferred) The README lists Oracle XE and other installed databases as prerequisites.

## Consequences
### Positive
- No tooling needed to read or run the script.
- The whole schema is in one file that a reader can scan.

### Negative
- The script is not safe to run twice. It fails when the database already exists.
- The script uses MySQL-style statements, while the README lists Oracle XE first (inferred).

### Risks
- Learners may run the script on a database that rejects `USE` and `CREATE DATABASE`. See [section 11](../architecture/11-risks-and-technical-debt.md).
