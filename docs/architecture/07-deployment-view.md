# 7. Deployment view

The repository is not deployed anywhere. It is cloned to a learner's machine. The only running
part is the MongoDB stack.

## How to run the MongoDB stack

1. Copy `Docker/How to install mongo /.env.example` to a file named .env in the same folder.
   Set real values there. Git ignores that file (see [ADR-0004](../adr/0004-credentials-from-gitignored-env-file.md)).
2. Run the command from that folder:

   ```bash
   docker compose -f MongoDB.yaml up
   ```

3. Stop it with `docker compose -f MongoDB.yaml down`. `Docker/Docker.md` also covers this.

The README gives the same steps.

## Environment variables

| Variable | Used by | Purpose |
|----------|---------|---------|
| `MONGO_ROOT_USERNAME` | `mongo` service | Root user created on the first start |
| `MONGO_ROOT_PASSWORD` | `mongo` service | Password of the root user |
| `ME_MONGO_USERNAME` | `mongo-express` service | Account mongo-express uses to log in to MongoDB |
| `ME_MONGO_PASSWORD` | `mongo-express` service | Password of that account |

## Runtime topology

```mermaid
flowchart TD
    H["Learner machine"]
    subgraph N["Mongo-Network bridge"]
        M["mongo on port 27017"]
        E["mongo-express on port 8081"]
    end
    H -->|"host port 28017"| M
    H -->|"host port 8081"| E
    E -->|"mongo:27017"| M
```

## Settings to know

- Both services restart with `restart: unless-stopped`.
- The file declares no volume. MongoDB data is not kept after the container is removed (inferred from the file).
- Image tags are not pinned, so the image version can change over time.
- The SQL script has no deployment step. It runs in whatever SQL server the learner uses.
