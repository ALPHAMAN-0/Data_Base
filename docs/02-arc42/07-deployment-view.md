# 7. Deployment view

This section describes where the repository runs. It is not deployed to a server: it is cloned to a learner's machine, and the only running part is the MongoDB stack.

Diagram: [C4 deployment diagram](../03-c4-model/05-deployment.md).

## How to run the MongoDB stack

1. Copy `Docker/How to install mongo /.env.example` to a file named `.env` in the same folder.
   Set your own values there. Git ignores that file (see [ADR-0004](../04-adr/0004-credentials-from-gitignored-env-file.md)).
2. From that folder, run:

   ```bash
   docker compose -f MongoDB.yaml up
   ```

3. Stop it with `docker compose -f MongoDB.yaml down`. The README gives the start steps.
   `Docker/Docker.md` shows the same stop command with a typo (see [section 11](11-risks-and-technical-debt.md), risk 9).

## How to run the SQL script

Load `DATA BASE/HR.sql` into a SQL server by hand, in a SQL client. The README names Oracle XE,
MySQL or PostgreSQL as targets. No deployment step exists in the repository.

## Environments

| Environment | Where it runs | How it is reached |
|-------------|---------------|-------------------|
| Learner machine (the only one) | Docker Engine for the MongoDB stack; the learner's own SQL server | Host ports 28017 (MongoDB) and 8081 (mongo-express) |
| Production | Not applicable: the repository has no hosted service. | Not applicable |

## Configuration

| Environment variable | Purpose | Required |
|----------------------|---------|----------|
| `MONGO_ROOT_USERNAME` | Root user created on the first start of the `mongo` service | Yes (Compose stops without it) |
| `MONGO_ROOT_PASSWORD` | Password of that root user | Yes |
| `ME_MONGO_USERNAME` | Account mongo-express uses to connect to MongoDB; it must exist in MongoDB | Yes |
| `ME_MONGO_PASSWORD` | Password of that account | Yes |

Names come from `.env.example` and `MongoDB.yaml`. No values are recorded here.

## Settings to know

- Both services use `restart: unless-stopped`.
- The file declares no volume, so MongoDB data is not kept after the container is removed (inferred from the file).
- The image tags are not pinned, so the image version can change over time.
- The published ports have no host address, so they bind to all host interfaces (inferred from Compose defaults).

**Evidence:** `Docker/How to install mongo /MongoDB.yaml`, `Docker/How to install mongo /.env.example`, `README.md`, `Docker/Docker.md`, `DATA BASE/HR.sql`
