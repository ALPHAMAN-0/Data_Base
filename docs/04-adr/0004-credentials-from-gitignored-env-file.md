---
status: accepted
date: 2026-11-25
decision-makers: project maintainers
---

# Credentials from a gitignored env file

## Context and Problem Statement

The Compose file needs a root password for MongoDB and an account for mongo-express. The
repository is public, so passwords written in the YAML file would be published with git history.
How should the Compose file get these values without storing them in the repository?

## Decision Drivers

* No real credential is committed to git
* The Compose file fails clearly when a value is missing

## Considered Options

* Read the four credential values from environment variables, set in a local env file
* Write the credentials in the YAML file
* Docker secrets

## Decision Outcome

Chosen option: "Read the four credential values from environment variables, set in a local env
file", because the values stay on the learner's machine, git ignores the file, and Compose stops
with a message that names the missing variable.

### Consequences

* Good, because real values stay on the learner's machine.
* Good, because the `${VAR:?message}` syntax in the Compose file gives a clear message when a value is missing or empty.
* Bad, because the learner must copy the example file and set values before the first start.

### Confirmation

`.gitignore` ignores `.env` and `.env.*` and keeps `.env.example`
(`Docker/How to install mongo /.env.example`, which holds placeholder values only). The Compose
file reads the four variables and contains no literal password.

## Pros and Cons of the Options

### Write the credentials in the YAML file

* Good, because it is simple and needs no extra file.
* Bad, because the passwords are committed to git and published with a public repository.

### Docker secrets

* Good, because secrets are kept out of the environment.
* Bad, because it needs more setup than a learning repository needs.
* Neutral, because the repository does not use Docker secrets (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Docker/How to install mongo /.env.example` (first added 2026-11-25 with commit `b7c36b5`),
`Docker/How to install mongo /MongoDB.yaml`, `.gitignore`. The original reasoning was not
recorded; points marked (inferred) are reconstructed.

Risk: `ME_CONFIG_MONGODB_URL` places the username and password in a connection string without
URL-encoding them. The example file warns about the characters `@`, `:` and `/`. See
[arc42 section 11](../02-arc42/11-risks-and-technical-debt.md).
