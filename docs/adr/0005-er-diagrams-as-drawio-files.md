# ADR-0005: ER diagrams as draw.io files

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is
unknown.

## Context
The learner practises ER design. Two practice models are kept in the repository:
`ER Diagram/Draw With Questions/Ecommarce.drawio` and `Cricket Club DataBase.drawio`. The README
asks the learner to open them in draw.io, at app.diagrams.net or in the VS Code extension.

## Decision
We keep ER diagrams as draw.io files in the repository.

## Alternatives Considered
### Alternative 1: Mermaid or PlantUML text
- **Pros**: Plain text diffs. Renders on GitHub (Mermaid).
- **Cons**: Less visual editing. Different from the course tool.
- **Why not**: (inferred) The course material uses draw.io, and the files are the practice answers.

### Alternative 2: Exported PNG images
- **Pros**: Opens anywhere.
- **Cons**: Cannot be edited back into a model.
- **Why not**: (inferred) The practice needs an editable model.

## Consequences
### Positive
- Learners can edit the models in a free tool.
- No build step is needed.

### Negative
- The `.drawio` files are XML and hard to review in a pull request.

### Risks
- The files depend on draw.io. A future draw.io release could change how they open.
