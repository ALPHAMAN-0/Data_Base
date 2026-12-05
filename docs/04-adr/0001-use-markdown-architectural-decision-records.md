---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this repository were not written down, so the reasons behind the
current design are hard to recover. The repository holds SQL scripts, a Docker Compose file,
draw.io diagrams and course material. Several choices shape how that material is used, for
example the database target and where credentials go. Those choices are visible only in the
files. How should decisions be recorded so they stay next to the files and are easy to review?

## Decision Drivers

* A new learner or maintainer can see why a choice was made (inferred)
* Records stay in the same repository as the files they describe
* Records are plain text that renders on GitHub

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the
repository, changes in the same commit (or pull request) as the code change, and has a
well-known structure that records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the repository is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

Changes to the structure or content of the repository include a new ADR in the same commit (or
pull request) as the change, and the [ADR index](README.md) lists every record. Reviewers check
this against the [Docs as Code guide](../01-docs-as-code/README.md).

## Pros and Cons of the Options

### MADR in `docs/04-adr/`

* Good, because it is plain Markdown with a fixed set of sections.
* Good, because the front matter (`status`, `date`, `decision-makers`) can be checked by a script.
* Bad, because the format needs a template and some discipline to keep current.

### Nygard-style ADRs

* Good, because the format is short (context, decision, status, consequences).
* Bad, because it has no standard place for options that were rejected, so trade-offs are harder to read (inferred).

### A wiki page outside the repository

* Good, because it is easy to edit without a commit.
* Bad, because it drifts from the code and is not reviewed with code changes.

### No written records

* Good, because nothing extra to maintain.
* Bad, because the reasons for each choice are lost.

## More Information

This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`.
The decision itself (write ADRs as Markdown in the repository) was first visible in the commit that
added the docs folders, `a68ecdf` on 2026-12-05.

Decisions made before this ADR (ADR-0002 to ADR-0005) were backfilled from the code on
2026-12-05 and converted to MADR on 2026-12-06. Evidence: `docs/adr/` (the earlier layout),
`README.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed.

See the [ADR index](README.md) and the [MADR site](https://adr.github.io/madr/).
