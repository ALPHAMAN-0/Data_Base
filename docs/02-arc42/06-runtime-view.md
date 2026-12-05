# 6. Runtime view

This section shows the two scenarios that matter. The repository has no server code, so both run on the learner's machine.

## Scenario 1: load the HR sample schema

The learner opens the script and runs it in a SQL client against a SQL server. The script is one
file: it creates the database, the tables, the keys and the sample rows. It is not safe to run twice
(see [section 11](11-risks-and-technical-debt.md), risk 3).

```mermaid
sequenceDiagram
    participant L as "Learner"
    participant C as "SQL client"
    participant S as "SQL Database Server"
    L->>C: "Open DATA BASE/HR.sql"
    C->>S: "Run the script"
    S->>S: "CREATE DATABASE HR and USE HR"
    S->>S: "CREATE 7 tables and the ALTER for departments.manager_id"
    S->>S: "INSERT sample rows"
    S-->>C: "Result of each statement"
    C-->>L: "Schema ready for queries"
```

Notes: the statements are in `DATA BASE/HR.sql`. A failure on the first `CREATE DATABASE` means the
database already exists. Each later statement depends on the earlier ones (foreign keys).

## Scenario 2: start MongoDB and mongo-express

Docker Compose reads the variables from the env file in the same folder. It stops with an error
if one of the four required variables is missing or empty, because each uses `${VAR:?message}`.

```mermaid
sequenceDiagram
    participant L as "Learner"
    participant D as "Docker Compose"
    participant M as "MongoDB Server"
    participant E as "mongo-express"
    L->>D: "docker compose -f MongoDB.yaml up"
    D->>D: "Check the four required variables"
    D->>M: "Start with the root user from MONGO_ROOT_USERNAME and MONGO_ROOT_PASSWORD"
    D->>E: "Start with the admin account from ME_MONGO_USERNAME and ME_MONGO_PASSWORD"
    E->>M: "Connect to mongo:27017 on Mongo-Network"
    L->>E: "Open host port 8081 in a browser"
    E-->>L: "Web admin UI"
```

The MongoDB server listens on container port 27017. The host reaches it on port 28017.
The Compose file declares no `depends_on` health check; `mongo-express` starts after the `mongo`
container starts, not after MongoDB is ready (inferred from the file).

**Evidence:** `DATA BASE/HR.sql`, `Docker/How to install mongo /MongoDB.yaml`, `Docker/How to install mongo /.env.example`
