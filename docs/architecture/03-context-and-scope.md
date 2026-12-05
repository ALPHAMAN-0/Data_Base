# 3. Context and scope

## Business context

The repository is used by a learner. The learner loads sample data into a SQL database, practises
SQL queries, draws ER diagrams and starts a MongoDB instance for practice.

## Technical context

The repository has no runtime of its own. It depends on these outside tools and services:

| Partner | Used for | Named in |
|---------|----------|----------|
| SQL database (Oracle XE, MySQL or PostgreSQL) | Runs `DATA BASE/HR.sql` | `README.md` |
| Docker Engine with Docker Compose | Runs `MongoDB.yaml` | `README.md`, `Docker/Docker.md` |
| Docker Hub images `mongo` and `mongo-express` | MongoDB server and web admin UI | `Docker/How to install mongo /MongoDB.yaml` |
| draw.io (app.diagrams.net or the VS Code extension) | Opens and edits `.drawio` files | `README.md` |

```mermaid
flowchart TD
    L["Learner"]
    R["Data_Base repository"]
    S["SQL database"]
    D["Docker Engine"]
    H["Docker Hub images"]
    W["draw.io editor"]
    L -->|"runs HR.sql"| S
    L -->|"runs compose file"| D
    D -->|"pulls mongo and mongo-express"| H
    L -->|"opens drawio files"| W
    R -.->|"provides files"| L
```

## Scope

In scope: the files listed in the building block view ([section 5](05-building-block-view.md)).
Out of scope: a running application, user accounts, deployment to a server.
