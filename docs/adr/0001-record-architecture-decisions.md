# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is
unknown; 2026-12-05 is the date this set of records was written.

## Context
The repository holds SQL scripts, a Compose file, diagrams and course material. Several choices
shape how the material is used, for example the database target and where credentials go. Those
choices are visible only in the files. A new contributor cannot see why they were made.

## Decision
We record architecture decisions as short Markdown ADRs in `docs/adr/`, using the Nygard format.

## Alternatives Considered
### Alternative 1: Keep decisions in the README only
- **Pros**: One file to read. Nothing extra to maintain.
- **Cons**: The README describes usage. It has no place for the reasons behind a choice.
- **Why not**: (inferred) The README has no decision section. Its structure covers usage only.

### Alternative 2: Use a wiki outside the repository
- **Pros**: Easy to edit without a pull request.
- **Cons**: Drifts from the code. Not reviewed with code changes.
- **Why not**: (inferred) The repository's docs rules keep docs in the same repository as the code.

## Consequences
### Positive
- Decisions are reviewed with the code they change.
- New decisions get a number and a status.

### Negative
- Each decision needs a short write-up. This adds work to a small repository.

### Risks
- ADRs go stale if they are not updated when a choice changes. Supersede them instead of editing.
