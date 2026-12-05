# C4 Level 1: System Context, Data_Base repository

This diagram shows the Data_Base repository as one box, the people who use it and the outside
tools it relies on. It is for everyone.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]<br/>Loads the SQL sample, runs the MongoDB stack and practises ER design"])
    maintainer(["<b>Maintainer</b><br/>[Person]<br/>Keeps the course material and setup files current"])
    repo["<b>Data_Base repository</b><br/>[Software System]<br/>Holds SQL practice, Docker setup and ER practice files"]
    sql["<b>SQL Database Server</b><br/>[External System]<br/>Runs the HR sample script (Oracle XE, MySQL or PostgreSQL)"]
    docker["<b>Docker Engine</b><br/>[External System]<br/>Runs the MongoDB stack from the Compose file"]
    hub["<b>Docker Hub</b><br/>[External System]<br/>Hosts the mongo and mongo-express images"]
    drawio["<b>draw.io Editor</b><br/>[External System]<br/>Opens and edits the .drawio files"]

    learner -->|"Clones and reads files from<br/>[Git over HTTPS]"| repo
    learner -->|"Runs the HR script and queries in<br/>[SQL]"| sql
    learner -->|"Starts the stack with<br/>[docker compose CLI]"| docker
    learner -->|"Opens and edits diagrams in<br/>[HTTPS or VS Code extension]"| drawio
    maintainer -->|"Commits course files and setup to<br/>[Git over HTTPS]"| repo
    docker -->|"Pulls images from<br/>[HTTPS]"| hub

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner,maintainer c4person
    class repo c4system
    class sql,docker,hub,drawio c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Learner | Person (role) | n/a | Practises SQL, runs the MongoDB stack and draws ER diagrams |
| Maintainer | Person (role) | n/a | Keeps the course material and setup files current |
| Data_Base repository | Software system | Git repository of files | Holds scripts, the Compose file, diagrams, course material and docs |
| SQL Database Server | External system | Oracle XE, MySQL or PostgreSQL (the README lists them) | Runs the HR sample script |
| Docker Engine | External system | Docker with Docker Compose | Runs the MongoDB stack |
| Docker Hub | External system | Container image registry | Hosts the `mongo` and `mongo-express` images |
| draw.io Editor | External system | app.diagrams.net or the VS Code draw.io extension | Opens the `.drawio` files |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | Data_Base repository | Clones and reads the files | Git over HTTPS |
| Learner | SQL Database Server | Runs the HR script and queries | SQL |
| Learner | Docker Engine | Starts and stops the stack | `docker compose` CLI |
| Learner | draw.io Editor | Opens and edits the ER diagrams | HTTPS or VS Code extension |
| Maintainer | Data_Base repository | Commits the files | Git over HTTPS |
| Docker Engine | Docker Hub | Pulls the two images | HTTPS |

**Evidence:** `README.md`, `DATA BASE/HR.sql`, `Docker/How to install mongo /MongoDB.yaml`, `ER Diagram/Draw With Questions/`, `git log` (maintainer commits)
