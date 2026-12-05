# Data_Base: documentation

Data_Base is a learning repository for relational databases, SQL, ER diagram design and Docker
for database environments. It holds SQL scripts, a Docker Compose file for MongoDB, draw.io ER
diagrams and course material. The main technologies are SQL (Oracle XE, MySQL or PostgreSQL),
MongoDB with mongo-express, Docker Compose and draw.io.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code and test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are... | Read |
|------------|------|
| New to the repository | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the files | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or checking requirements | [Traceability matrix](05-rtm/README.md) |
| Starting the MongoDB stack | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) and [C4 deployment](03-c4-model/05-deployment.md) |

## Other documentation

These files are outside `docs/`. They were not changed by this documentation set.

- [README.md](../README.md): the repository README, with the setup steps and the folder list.
- [ARCHITECTURE.md](../ARCHITECTURE.md): an earlier architecture note at the repository root (generated notes, not checked here).
- [CLAUDE.md](../CLAUDE.md): notes for coding agents at the repository root.
- [Instruction.md](../Instruction.md): a setup instruction file at the repository root.
- [DATA BASE.md](../DATA%20BASE.md), [Docker.md](../Docker.md), [ER Diagram.md](../ER%20Diagram.md), [Image.md](../Image.md): short component notes at the repository root.
- [Docker/Docker.md](../Docker/Docker.md): the Docker commands cheat sheet.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `a68ecdf` | Whole repository (migrated from the 2026-12-05 layout) |
