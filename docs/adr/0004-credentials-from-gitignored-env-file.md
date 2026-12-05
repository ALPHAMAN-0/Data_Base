# ADR-0004: Credentials from a gitignored env file

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is
unknown.

## Context
The Compose file needs a root password for MongoDB and an account for mongo-express. The
repository is public. Passwords in the YAML file would be committed to git.

## Decision
We read the four credential values from environment variables. The Compose file fails if one is
missing. The learner sets the values in a local env file. The `.gitignore` file ignores env files,
except the example at `Docker/How to install mongo /.env.example`, which holds placeholders.

## Alternatives Considered
### Alternative 1: Write the credentials in the YAML file
- **Pros**: Simple. Works with no extra file.
- **Cons**: Passwords are committed to git and published.
- **Why not**: The repository is public and the README says never to commit credentials.

### Alternative 2: Docker secrets
- **Pros**: Secrets are kept out of the environment.
- **Cons**: More setup for a learning repository.
- **Why not**: (inferred) The repository does not use Docker secrets.

## Consequences
### Positive
- Real values stay on the learner's machine.
- The `:?` syntax gives a clear message when a value is missing.

### Negative
- The learner must copy the example file and set values before the first start.

### Risks
- The mongo-express URL puts the values in a connection string without encoding them (see [section 11](../architecture/11-risks-and-technical-debt.md)).
