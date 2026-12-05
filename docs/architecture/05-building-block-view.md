# 5. Building block view

## Level 1: folders

```mermaid
flowchart TD
    A["DATA BASE"]
    B["Docker"]
    C["ER Diagram"]
    D["Image"]
    A ~~~ B
    C ~~~ D
```

The blocks do not call each other. The lines above only set the layout.

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| SQL practice | HR sample schema, course slides, lab documents, lab task | `DATA BASE/` |
| Docker | Docker commands cheat sheet and the MongoDB Compose setup | `Docker/` |
| ER diagrams | draw.io practice files | `ER Diagram/` |
| Images | Image used by the root `README.md` and screenshots | `Image/` |

## Level 2: contents of the two main blocks

### SQL practice (`DATA BASE/`)

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| HR schema script | Creates database HR with 7 tables, constraints and sample rows | `DATA BASE/HR.sql` |
| Course material | Eight lecture decks and two lab documents | `DATA BASE/AIUB Course/` |
| Lab task | One SQL lab task PDF | `DATA BASE/Task/` |
| Introduction | One screenshot about database concepts | `DATA BASE/Inturduction/` |
| Oracle XE notes | Listed in the README as setup materials. The path is a one-line file (see [section 11](11-risks-and-technical-debt.md)) | `DATA BASE/Oracle-XE` |

The HR schema has these tables: `regions`, `countries`, `locations`, `departments`, `jobs`,
`employees` and `job_history`. `departments.manager_id` links to `employees` with a constraint
added after both tables exist.

### Docker (`Docker/`)

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Cheat sheet | Docker commands for images, containers, volumes, networks and Docker Hub | `Docker/Docker.md` |
| MongoDB stack | Compose file with a `mongo` service and a `mongo-express` service | `Docker/How to install mongo /MongoDB.yaml` |
| Environment example | Names of the four variables the stack needs | `Docker/How to install mongo /.env.example` |

### ER diagrams (`ER Diagram/Draw With Questions/`)

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Cricket Club diagram | Practice ER model (club, team, player, coach and related entities) | `ER Diagram/Draw With Questions/Cricket Club DataBase.drawio` |
| E-commerce diagram | Practice ER model (customer, order, product, payment and related entities) | `ER Diagram/Draw With Questions/Ecommarce.drawio` |
