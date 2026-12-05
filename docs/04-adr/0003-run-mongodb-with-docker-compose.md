---
status: accepted
date: 2025-04-02
decision-makers: project maintainers
---

# Run MongoDB with Docker Compose

## Context and Problem Statement

The learner needs a MongoDB server and a web admin UI for practice. The folder is named
"How to install mongo", so installing MongoDB on the host was the first idea. The repository
holds one Compose file, `Docker/How to install mongo /MongoDB.yaml`, which starts two services on
a bridge network. How should the MongoDB server and its admin UI be started?

## Decision Drivers

* One command should start the server and the UI (inferred)
* The same steps should work on any machine with Docker (inferred)

## Considered Options

* Run MongoDB and mongo-express as containers, started with one Docker Compose command
* Install MongoDB on the host
* Use a hosted MongoDB service

## Decision Outcome

Chosen option: "Run MongoDB and mongo-express as containers, started with one Docker Compose
command", because the repository already has a Docker section and a Compose file, and one command
starts both services.

### Consequences

* Good, because one command starts the stack, and the same file works on any machine with Docker Compose.
* Good, because the web admin UI starts with the database.
* Bad, because Docker must be installed first.
* Bad, because no volume is declared, so a removed container loses its data.
* Bad, because the image tags are not pinned, so the image version can change over time.

### Confirmation

`Docker/How to install mongo /MongoDB.yaml` defines the `mongo` and `mongo-express` services and
the `Mongo-Network` bridge network. The learner starts the stack with
`docker compose -f MongoDB.yaml up` from that folder (see [deployment view](../02-arc42/07-deployment-view.md)).

## Pros and Cons of the Options

### Install MongoDB on the host

* Good, because no Docker is needed and MongoDB runs as a normal service.
* Bad, because the install steps differ by operating system.
* Bad, because it is hard to remove cleanly.
* Neutral, because the repository has a Docker section and a Compose file, so the author chose containers (inferred).

### Use a hosted MongoDB service

* Good, because there is no local setup.
* Bad, because it needs an account and network access.
* Neutral, because the repository shows no account setup (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Docker/How to install mongo /MongoDB.yaml` (first added 2025-04-02), `Docker/Docker.md`,
`README.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed.

Risks: the file publishes both ports without a host address prefix, so they bind to all host
interfaces, and it sets no mongo-express login variable (inferred from image defaults, not
verified). See [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md).
