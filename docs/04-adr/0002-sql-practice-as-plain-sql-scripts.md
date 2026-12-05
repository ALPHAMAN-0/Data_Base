---
status: accepted
date: 2025-06-29
decision-makers: project maintainers
---

# SQL practice as plain SQL scripts

## Context and Problem Statement

The practice material is a sample HR database. A learner loads it once and then runs queries.
The README asks the learner to load the HR script into a database instance. The repository has
no build or migration tooling. Its only database file is `DATA BASE/HR.sql`, which creates the
database, the tables and the sample rows in one run. How should the SQL practice material be
delivered to a learner?

## Decision Drivers

* The learner needs few steps before the first query (inferred)
* The material is for one-time loading, not for ongoing schema changes (inferred)

## Considered Options

* Plain SQL script run by hand in a SQL client
* Migration tool (for example Flyway or Liquibase)
* Database container from a Compose file

## Decision Outcome

Chosen option: "Plain SQL script run by hand in a SQL client", because one file builds and fills
the HR sample schema, and no tool has to be installed to read or run it.

### Consequences

* Good, because no tooling is needed to read or run the script.
* Good, because the whole schema is in one file that a reader can scan.
* Bad, because the script is not safe to run twice. It fails when the database already exists.
* Bad, because the script uses MySQL-style statements (`CREATE DATABASE`, `USE`), while the README lists Oracle XE first (inferred).

### Confirmation

`DATA BASE/HR.sql` is the only file with schema statements. The repository has no migration tool
folder or configuration, so the choice still holds (checked by the file list).

## Pros and Cons of the Options

### Migration tool (for example Flyway or Liquibase)

* Good, because it tracks which changes ran.
* Good, because it can be run again safely.
* Bad, because it adds a tool and configuration that the learner must install.
* Neutral, because the repository has no tool configuration and the material is for one-time loading (inferred).

### Database container from a Compose file

* Good, because the same database runs on every machine.
* Bad, because it needs Docker and a database image, and this is not used for the SQL material.
* Bad, because the README lists installed databases (Oracle XE, MySQL, PostgreSQL) as prerequisites, not containers (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`DATA BASE/HR.sql` (first added 2025-06-29), `README.md`. The original reasoning was not
recorded; points marked (inferred) are reconstructed.

Risk: a learner may run the script on a database that rejects `CREATE DATABASE` and `USE`. See
[arc42 section 11](../02-arc42/11-risks-and-technical-debt.md).
