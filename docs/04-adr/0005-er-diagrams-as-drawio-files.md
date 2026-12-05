---
status: accepted
date: 2025-04-02
decision-makers: project maintainers
---

# ER diagrams as draw.io files

## Context and Problem Statement

The learner practises entity-relationship (ER) design. Two practice models are kept in the
repository: `ER Diagram/Draw With Questions/Ecommarce.drawio` and
`ER Diagram/Draw With Questions/Cricket Club DataBase.drawio`. The README asks the learner to open
them in draw.io, at app.diagrams.net or in the VS Code extension. In what format should the ER
diagrams be kept?

## Decision Drivers

* The learner can edit the models, not only view them (inferred)
* No build step is needed to open the files (inferred)

## Considered Options

* draw.io files kept in the repository
* Mermaid or PlantUML text
* Exported PNG images

## Decision Outcome

Chosen option: "draw.io files kept in the repository", because the course material uses draw.io,
the files are editable in a free tool, and no build step is needed.

### Consequences

* Good, because learners can edit the models in a free tool.
* Good, because no build step is needed.
* Bad, because the `.drawio` files are XML and are hard to review in a pull request or diff.

### Confirmation

The two `.drawio` files exist in `ER Diagram/Draw With Questions/`, and the README links the
draw.io editor for them.

## Pros and Cons of the Options

### Mermaid or PlantUML text

* Good, because text diffs are readable, and Mermaid renders on GitHub.
* Bad, because it is less visual to edit and differs from the course tool.
* Neutral, because the course material uses draw.io and the files are the practice answers (inferred).

### Exported PNG images

* Good, because the image opens anywhere.
* Bad, because it cannot be edited back into a model.
* Neutral, because the practice needs an editable model (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`ER Diagram/Draw With Questions/Ecommarce.drawio`, `ER Diagram/Draw With Questions/Cricket Club DataBase.drawio`
(first added 2025-04-02), `README.md`. The original reasoning was not recorded; points marked
(inferred) are reconstructed.

Risk: the files depend on draw.io. A future draw.io release could change how they open.
