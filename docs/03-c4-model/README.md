# C4 model

The C4 model shows the architecture as maps at different zoom levels: first the whole
repository with its users and outside systems, then its runnable parts, then the parts
inside them. This folder holds the diagrams. The [arc42 pages](../02-arc42/README.md) link here
instead of copying them.

| Level | Page | Shows | For |
|-------|------|-------|-----|
| 1 | [01-system-context.md](01-system-context.md) | The repository, its users and outside systems | Everyone |
| 2 | [02-container.md](02-container.md) | The runnable parts and data stores and how they talk | Technical readers |
| 3 | [03-component.md](03-component.md) | Parts inside one container (none needed here) | Developers |
| 4 | [04-code.md](04-code.md) | Tables of the HR sample schema and their keys | Developers |
| + | [05-deployment.md](05-deployment.md) | Where the containers run on a learner's machine | Operators |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology and a one-line responsibility.
2. Every arrow points one way and has a label: a verb phrase and the protocol or technology.
3. Every diagram has a heading that says its level and scope.
4. A diagram has at most about 15 to 20 elements.
5. The same names are used on every level, in arc42, in the ADRs and in the RTM.
6. Only what exists in the files is drawn. Platform behaviour that the files do not show is
   marked `(inferred)`.

The container for this repository is a collection of practice material, not one application.
Each runnable group (the SQL script, the MongoDB stack, the ER files) is one container.
