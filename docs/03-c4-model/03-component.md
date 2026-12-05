# C4 Level 3: Component, Data_Base repository

This level shows the parts inside one container. No component diagram is drawn, because none of
the containers has internal modules that the files show.

## Containers without a component diagram

- **HR Schema Script:** No component diagram for the HR Schema Script: it is one SQL file with
  three kinds of statements in order (database and tables, key constraints, sample rows). It has no modules.
- **MongoDB Server:** No component diagram for the MongoDB Server: it is the official `mongo`
  image, and this repository holds no code for it.
- **mongo-express:** No component diagram for mongo-express: it is the official `mongo-express`
  image, configured by environment variables only.
- **ER Diagram Files:** No component diagram for the ER Diagram Files: each `.drawio` file is one
  diagram with no code behind it.

If the repository later adds code (for example a script that loads the schema), add a section
here with its modules and a Level 3 diagram.

**Evidence:** `DATA BASE/HR.sql`, `Docker/How to install mongo /MongoDB.yaml`, `ER Diagram/Draw With Questions/`
