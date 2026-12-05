# 1. Introduction and goals

This section says what the repository is for, what it offers a learner and which qualities matter most.

## Requirements overview

Data_Base is a learning collection of database practice material. It has no application code.
The full list of requirements with IDs is in the [RTM](../05-rtm/README.md).

- SQL practice: a sample HR database as one script, `DATA BASE/HR.sql` (FR-01, [RTM](../05-rtm/README.md)).
- Course material: seven slide decks, two lab documents, one lab task PDF and one screenshot (FR-03).
- Docker: a commands cheat sheet and a MongoDB stack with a web admin UI (FR-05 to FR-08).
- ER design: two draw.io practice models (FR-04).
- Secrets: credentials are read from a local env file that git ignores (FR-08, NFR-01).

## Quality goals

| Priority | Quality goal | Motivation |
|----------|--------------|------------|
| 1 | Security (ISO 25010) | Credentials must stay out of a public repository. NFR-01 and NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)). Motivation (inferred). |
| 2 | Usability (learnability) | A learner should run each script or compose file in a few steps. (inferred from the README and the file layout) |
| 3 | Portability (reproducibility) | The same files give the same setup on any machine with the listed tools. FR-06 ([RTM](../05-rtm/README.md)). (inferred) |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Learner | Loads the SQL sample, runs the MongoDB stack and practises ER design |
| Maintainer | Keeps the course material and setup files current |
| Course instructor (inferred) | Source of the lab task and slides in `DATA BASE/AIUB Course/` and `DATA BASE/Task/` |

**Evidence:** `README.md`, `DATA BASE/HR.sql`, `Docker/How to install mongo /MongoDB.yaml`, `Docker/How to install mongo /.env.example`, `.gitignore`
