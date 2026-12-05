# 6. Runtime view

Two scenarios matter. The repository has no server code, so both run on the learner's machine.

## Scenario 1: load the HR sample schema

The script is a single file. It creates the database, the tables, the keys and the sample rows.
It is not safe to run twice (see [section 11](11-risks-and-technical-debt.md)).

```mermaid
sequenceDiagram
    participant L as "Learner"
    participant C as "SQL client"
    participant S as "SQL server"
    L->>C: "Open DATA BASE/HR.sql"
    C->>S: "Run the script"
    S->>S: "CREATE DATABASE HR and USE HR"
    S->>S: "CREATE 7 tables"
    S->>S: "INSERT sample rows"
    S-->>C: "Result of each statement"
    C-->>L: "Schema ready for queries"
```

## Scenario 2: start MongoDB and mongo-express

Docker Compose reads the variables it needs from the env file in the same folder. It stops with
an error if one of the four required variables is empty or missing.

```mermaid
sequenceDiagram
    participant L as "Learner"
    participant D as "Docker Compose"
    participant M as "mongo container"
    participant E as "mongo-express container"
    L->>D: "docker compose -f MongoDB.yaml up"
    D->>D: "Check required variables"
    D->>M: "Start with root user from env"
    D->>E: "Start with admin URL built from env"
    E->>M: "Connect to mongo:27017 on Mongo-Network"
    L->>E: "Open host port 8081 in a browser"
    E-->>L: "Web admin UI"
```

The MongoDB server listens on container port 27017. The host reaches it on port 28017.
