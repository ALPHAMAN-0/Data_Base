# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
    Q["Quality"]
    Q --> L["Learnability"]
    Q --> R["Reproducibility"]
    Q --> S["Security"]
    L --> L1["Steps are short and written down"]
    R --> R1["Same files give the same setup"]
    S --> S1["No real secrets in git"]
```

The repository does not define these qualities. The tree is inferred from the content.

## Quality scenarios

These scenarios describe what the code is meant to allow. No measured targets exist in the repository.

| ID | Quality | Scenario | Response shown by the code |
|----|---------|----------|----------------------------|
| QS-01 | Learnability | A learner wants the sample schema | One script, `DATA BASE/HR.sql`, creates and fills the schema |
| QS-02 | Reproducibility | A learner starts MongoDB on a new machine | One Compose file and one example env file. README lists the steps |
| QS-03 | Security | A learner fills in real passwords | The env file is ignored by git. The example file holds placeholders only |
| QS-04 | Security | The stack starts without credentials | Compose stops with an error that names the missing variable |

Measures: not defined in the repository (no SLAs, timings or counts are stated).
