# 3. Context and scope

This section shows who uses the repository, which outside tools it depends on and where its scope ends.

## Business context

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Learner | Commands to run the HR script, Compose commands, edits to the `.drawio` files | The HR schema loaded in a SQL database, a running MongoDB stack, editable ER diagrams |
| Maintainer | Commits of course files, scripts and setup files | The repository history that learners clone |

## Technical context

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| HR script to SQL database | SQL statements | SQL client or SQL server (Oracle XE, MySQL or PostgreSQL, per the README) |
| Compose file to Docker Engine | Compose YAML | `docker compose` CLI |
| Docker Engine to Docker Hub | Container image pull | HTTPS |
| Learner to mongo-express | HTTP | Host port 8081 |
| mongo-express to MongoDB | MongoDB wire protocol | Bridge network, `mongo:27017` |
| Learner to draw.io | `.drawio` XML | app.diagrams.net or the VS Code draw.io extension |

Endpoints and credentials are set through the env variable names `MONGO_ROOT_USERNAME`,
`MONGO_ROOT_PASSWORD`, `ME_MONGO_USERNAME` and `ME_MONGO_PASSWORD`. Their values are not in the repository.

**Diagram:** [C4 Level 1: System Context](../03-c4-model/01-system-context.md)

## Scope

- **Inside the repository:** the SQL script, the course material, the lab task, the Docker cheat
  sheet, the MongoDB Compose file, the env example file, the two ER diagram files and the docs.
- **Outside the repository:** the SQL database server, Docker Engine and Docker Hub, the draw.io
  editor, and any running application (there is none). User accounts and deployment to a server
  are also out of scope.

**Evidence:** `README.md`, `DATA BASE/HR.sql`, `Docker/How to install mongo /MongoDB.yaml`, `Docker/How to install mongo /.env.example`
