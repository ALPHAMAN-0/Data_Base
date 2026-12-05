# 10. Quality requirements

This section lists the qualities the repository is meant to deliver and how each is checked. The
repository does not state these qualities; the tree is inferred from the files.

## Quality tree

```mermaid
flowchart LR
    Q["Quality"]
    Q --> S["Security"]
    Q --> U["Usability"]
    Q --> P["Portability"]
    S --> QS3["QS-03"]
    S --> QS4["QS-04"]
    U --> QS1["QS-01"]
    P --> QS2["QS-02"]
```

## Quality scenarios

Each scenario is source, stimulus, response. No measure is stated in the repository, so each target is not defined.

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Usability | A learner wants the sample schema: one script, `DATA BASE/HR.sql`, creates and fills the schema | Target not defined | FR-01 ([RTM](../05-rtm/README.md)) |
| QS-02 | Portability | A learner starts MongoDB on a new machine: one Compose file and one example env file, with the steps in the README | Target not defined | FR-06 ([RTM](../05-rtm/README.md)) |
| QS-03 | Security | A learner fills in real passwords: the env file is ignored by git, and the example file holds placeholders only | Target not defined | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-04 | Security | The stack is started without credentials: Compose stops with an error that names the missing variable | Target not defined | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

No SLAs, timings or counts are stated in the repository.

**Evidence:** `DATA BASE/HR.sql`, `Docker/How to install mongo /MongoDB.yaml`, `Docker/How to install mongo /.env.example`, `.gitignore`
