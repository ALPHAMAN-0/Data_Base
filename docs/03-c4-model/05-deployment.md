# C4 Deployment: MongoDB stack on a learner's machine

This supplementary diagram shows where the containers run when a learner starts the MongoDB stack
with the Compose file. The repository is not deployed to a server. The SQL script has no
deployment step; it runs in whatever SQL server the learner uses.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]"])
    subgraph machine ["Learner machine [Deployment node: laptop or desktop]"]
        subgraph engine ["Docker Engine [Deployment node: Docker Compose project]"]
            subgraph net ["Mongo-Network [Deployment node: bridge network]"]
                mongoI[("<b>MongoDB Server</b><br/>[Container: mongo, container name Mongo]<br/>Container port 27017")]
                mexpI["<b>mongo-express</b><br/>[Container: mongo-express, container name Mongo-Express]<br/>Container port 8081"]
            end
        end
        sqlI[("<b>SQL Database Server</b><br/>[Deployment node: installed by the learner (inferred)]<br/>Oracle XE, MySQL or PostgreSQL")]
    end

    learner -->|"Opens the admin UI at host port 8081<br/>[HTTP]"| mexpI
    learner -->|"Connects to host port 28017<br/>[MongoDB protocol]"| mongoI
    mexpI -->|"Connects to mongo:27017 on the bridge network<br/>[MongoDB protocol]"| mongoI
    learner -->|"Runs HR.sql in<br/>[SQL]"| sqlI

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner c4person
    class mongoI,mexpI c4container
    class sqlI c4external
    style machine fill:none,stroke:#444444
    style engine fill:none,stroke:#444444
    style net fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Settings shown

| Setting | Value in `MongoDB.yaml` | Note |
|---------|-------------------------|------|
| Host port for MongoDB | `28017` mapped to container `27017` | No host address prefix, so all host interfaces (inferred from Compose defaults) |
| Host port for mongo-express | `8081` mapped to container `8081` | No host address prefix, so all host interfaces (inferred from Compose defaults) |
| Network | `Mongo-Network`, bridge | Both services attach to it |
| Restart policy | `unless-stopped` for both services | Restarts after a failure or a Docker restart |
| Volume | None declared | MongoDB data is lost when the container is removed |

**Evidence:** `Docker/How to install mongo /MongoDB.yaml`, `Docker/How to install mongo /.env.example`, `README.md`, `Docker/Docker.md`
