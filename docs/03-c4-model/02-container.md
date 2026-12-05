# C4 Level 2: Container, Data_Base repository

This diagram zooms into the repository. It shows the four runnable or stored parts and how they
talk to outside systems. It is for technical readers.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]"])
    subgraph boundary ["Data_Base repository [Software System]"]
        hr["<b>HR Schema Script</b><br/>[Container: SQL script]<br/>Creates the HR tables, keys and sample rows"]
        mongo[("<b>MongoDB Server</b><br/>[Container: mongo image]<br/>Stores documents; root user from env variables")]
        mexp["<b>mongo-express</b><br/>[Container: mongo-express image]<br/>Web admin UI for MongoDB on port 8081"]
        er[("<b>ER Diagram Files</b><br/>[Container: draw.io XML files]<br/>Two practice ER models")]
    end
    sql["<b>SQL Database Server</b><br/>[External System]"]
    dockerEng["<b>Docker Engine</b><br/>[External System]"]
    hub["<b>Docker Hub</b><br/>[External System]"]
    drawio["<b>draw.io Editor</b><br/>[External System]"]

    learner -->|"Runs the script in<br/>[SQL client]"| hr
    hr -->|"Creates and fills the schema in<br/>[SQL]"| sql
    learner -->|"Starts the stack with<br/>[docker compose]"| dockerEng
    dockerEng -->|"Pulls images from<br/>[HTTPS]"| hub
    learner -->|"Opens the admin UI at host port 8081<br/>[HTTP]"| mexp
    mexp -->|"Reads and administers data using<br/>[MongoDB protocol, mongo:27017]"| mongo
    learner -->|"Opens and edits the files in<br/>[draw.io]"| drawio
    drawio -->|"Reads and writes<br/>[XML]"| er

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner c4person
    class hr,mongo,mexp,er c4container
    class sql,dockerEng,hub,drawio c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| HR Schema Script | Container (SQL script) | SQL, MySQL-style statements (inferred) | Creates database `HR`, seven tables and the sample rows |
| MongoDB Server | Container and data store | Official `mongo` image, no tag | Stores MongoDB data; creates the root user on first start |
| mongo-express | Container | Official `mongo-express` image, no tag | Web admin UI for the MongoDB server |
| ER Diagram Files | Container and data store | draw.io XML (`.drawio`) | Two practice ER models for editing |
| SQL Database Server | External system | Oracle XE, MySQL or PostgreSQL | Runs the HR script; not part of the repository |
| Docker Engine | External system | Docker Compose | Runs the two MongoDB containers |
| Docker Hub | External system | Container registry | Source of the two images |
| draw.io Editor | External system | app.diagrams.net or VS Code extension | Edits the `.drawio` files |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | HR Schema Script | Runs the script | SQL client |
| HR Schema Script | SQL Database Server | Creates and fills the schema | SQL |
| Learner | Docker Engine | Starts the stack | `docker compose` CLI |
| Docker Engine | Docker Hub | Pulls the images | HTTPS |
| Learner | mongo-express | Uses the admin UI | HTTP on host port 8081 |
| mongo-express | MongoDB Server | Connects with the admin account from env variables | MongoDB protocol on `mongo:27017` |
| Learner | draw.io Editor | Opens and edits the diagrams | draw.io |
| draw.io Editor | ER Diagram Files | Reads and writes the models | XML |

The MongoDB Server is reachable from the host on port 28017 (container port 27017). Port 28017 is
not drawn here; it is shown in the [deployment diagram](05-deployment.md).

**Evidence:** `DATA BASE/HR.sql`, `Docker/How to install mongo /MongoDB.yaml`, `Docker/How to install mongo /.env.example`, `ER Diagram/Draw With Questions/Ecommarce.drawio`, `ER Diagram/Draw With Questions/Cricket Club DataBase.drawio`
