# ADR-0003: Run MongoDB with Docker Compose

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is
unknown.

## Context
The learner needs a MongoDB server and a web admin UI for practice. The folder is named
"How to install mongo", so installing MongoDB on the host was the first idea. The repository
holds one Compose file, `Docker/How to install mongo /MongoDB.yaml`. It starts two services on a
bridge network.

## Decision
We run MongoDB and mongo-express as containers, started with one Docker Compose command.

## Alternatives Considered
### Alternative 1: Install MongoDB on the host
- **Pros**: No Docker needed. Runs as a normal service.
- **Cons**: Install steps differ by operating system. Hard to remove cleanly.
- **Why not**: (inferred) The repository has a Docker section and a Compose file, so the author chose containers.

### Alternative 2: Use a hosted MongoDB service
- **Pros**: No local setup.
- **Cons**: Needs an account and network access. The repository shows no account setup.
- **Why not**: (inferred) Not described in the repository.

## Consequences
### Positive
- One command starts the stack. The same file works on any machine with Docker Compose.
- The web admin UI starts with the database.

### Negative
- Docker must be installed. Data is not kept in a volume, so a removed container loses its data.
- Image tags are not pinned.

### Risks
- The UI may be reachable without login (see [section 11](../architecture/11-risks-and-technical-debt.md)).
