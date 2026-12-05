# 5. Building block view

This section shows the folders of the repository as building blocks, and the contents of the main ones.

## Level 1: whitebox of the repository

Short summary: the repository has four content folders. They do not call each other.
The [C4 Level 2 page](../03-c4-model/02-container.md) shows the runnable parts.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| SQL practice | HR sample schema, course slides, lab documents, lab task | `DATA BASE/` |
| Docker | Docker commands cheat sheet and the MongoDB Compose setup | `Docker/` |
| ER diagrams | draw.io practice files | `ER Diagram/` |
| Images | One image file (`image1.png`) | `Image/` |
| Architecture docs | This documentation set | `docs/` |

The blocks do not call each other. The top-level root files `README.md`, `ARCHITECTURE.md`,
`CLAUDE.md`, `Instruction.md` and the short notes `DATA BASE.md`, `Docker.md`, `ER Diagram.md`
and `Image.md` are not part of any block; they describe the repository.

## Level 2: contents of the main blocks

### SQL practice (`DATA BASE/`)

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| HR schema script | Creates database `HR`, seven tables, keys and sample rows | `DATA BASE/HR.sql` |
| Course material | Seven lecture decks (numbered 1 to 5, 7 and 8) and two lab documents | `DATA BASE/AIUB Course/` |
| Lab task | One SQL lab task PDF | `DATA BASE/Task/` |
| Introduction | One screenshot about database concepts | `DATA BASE/Inturduction/` |
| Oracle XE note | One line of text, `OracleXE 10g`. The README calls this path a folder (see [section 11](11-risks-and-technical-debt.md)) | `DATA BASE/Oracle-XE` |

The HR schema has these tables: `regions`, `countries`, `locations`, `departments`, `jobs`,
`employees` and `job_history`. `departments.manager_id` refers to `employees`; that constraint is
added after both tables exist. The table details are in [C4 Level 4](../03-c4-model/04-code.md).

### Docker (`Docker/`)

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Cheat sheet | Docker commands for images, containers, volumes, networks and Docker Hub | `Docker/Docker.md` |
| MongoDB stack | Compose file with a `mongo` service and a `mongo-express` service on `Mongo-Network` | `Docker/How to install mongo /MongoDB.yaml` |
| Environment example | Names of the four variables the stack needs, with placeholder values | `Docker/How to install mongo /.env.example` |

### ER diagrams (`ER Diagram/Draw With Questions/`)

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Cricket Club diagram | Practice ER model with club, team, player, coach, manager and match entities | `ER Diagram/Draw With Questions/Cricket Club DataBase.drawio` |
| E-commerce diagram | Practice ER model with customer, order, product, payment and employee entities | `ER Diagram/Draw With Questions/Ecommarce.drawio` |

### Images (`Image/`)

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Repository image | One PNG file. No Markdown file of the repository links to it (inferred) | `Image/image1.png` |

## Important interfaces

- The Compose file's `mongo-express` service reaches `mongo` by the name `mongo` on `Mongo-Network`.
- The env file is read by Compose from the same folder as `MongoDB.yaml`.
- No other interface between blocks exists.

**Evidence:** `DATA BASE/`, `Docker/`, `ER Diagram/Draw With Questions/`, `Image/`, `README.md`, `git ls-files`
