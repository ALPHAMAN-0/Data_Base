# 8. Crosscutting concepts

This section lists the concepts that appear in more than one part of the repository.

## Authentication

The MongoDB root user is created from `MONGO_ROOT_USERNAME` and `MONGO_ROOT_PASSWORD` on the first
start. mongo-express connects to MongoDB with the account in `ME_MONGO_USERNAME` and
`ME_MONGO_PASSWORD` (the `ME_CONFIG_MONGODB_ADMIN*` variables). The Compose file sets no login
variable for the mongo-express web UI itself (see [section 11](11-risks-and-technical-debt.md), risk 1).
The SQL script creates no users.

Evidence: `Docker/How to install mongo /MongoDB.yaml`

## Configuration

Environment variables only. The Compose file uses `${VAR:?message}` for each of the four
credentials, so a missing or empty value stops the start with a message that names the variable.

Evidence: `Docker/How to install mongo /MongoDB.yaml`, `Docker/How to install mongo /.env.example`

## Secrets

Real values stay in a local env file that git ignores. `.gitignore` ignores `.DS_Store`, `Thumbs.db`,
`.env` and `.env.*`, and keeps `.env.example` (`!.env.example`). The example file holds placeholder
values only and says that the local file must not be committed.

Evidence: `.gitignore`, `Docker/How to install mongo /.env.example`

## Input validation and data integrity

The SQL script relies on database constraints: primary keys, foreign keys, `NOT NULL`, and `UNIQUE`
on `employees.email`. No application validation exists.

Evidence: `DATA BASE/HR.sql`

## Persistence

SQL data lives in the database the learner loads the script into. MongoDB data has no declared
volume, so it is lost when the container is removed (see [section 7](07-deployment-view.md)).

Evidence: `DATA BASE/HR.sql`, `Docker/How to install mongo /MongoDB.yaml`

## Error handling and logging

Not applicable: no application code. Compose errors are shown by Docker. `Docker/Docker.md` lists
`docker logs <container_id>` for container output.

Evidence: `Docker/Docker.md`

## Internationalisation

Not applicable: the content is in English. The HR sample data uses English names and cities.

## Documentation

Markdown files and Mermaid diagrams. The entry point is the [docs index](../README.md).
The rules for keeping them current are in the [Docs as Code guide](../01-docs-as-code/README.md).

Evidence: `docs/README.md`
