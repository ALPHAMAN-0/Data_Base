# 11. Risks and technical debt

This section lists the real gaps found in the files, highest priority first. Each has a suggested mitigation.

| # | Risk or debt | Evidence | Impact | Suggested mitigation |
|---|--------------|----------|--------|----------------------|
| 1 | The published ports bind to all host interfaces, and the mongo-express web UI has no login variable set, so the UI may be reachable from the local network without a login (inferred from image defaults, not verified) | `Docker/How to install mongo /MongoDB.yaml` (ports `8081:8081` and `28017:27017`, no UI login variable) | High: anyone on the same network may reach the admin UI | Bind the ports to `127.0.0.1` (for example `127.0.0.1:8081:8081`) and set the mongo-express basic-auth variables |
| 2 | MongoDB data is lost when the container is removed | `Docker/How to install mongo /MongoDB.yaml` declares no volume | Medium: practice data disappears on `docker compose down` or container removal | Add a named volume for the MongoDB data directory of the official image |
| 3 | The HR script cannot run twice | It starts with `CREATE DATABASE HR` and `CREATE TABLE` with no `IF NOT EXISTS` or drop step (`DATA BASE/HR.sql`) | Medium: a second run fails at the first statement | Add a drop step, or a note that the learner must drop the database first |
| 4 | The HR script may not run on the database named first in the README | `DATA BASE/HR.sql` uses `CREATE DATABASE` and `USE`. Oracle XE does not accept these as written (inferred). The README lists Oracle XE first | Medium: the learner may get errors on the first run | Add one script per target database, or name one target in the README |
| 5 | The lab task does not match the HR data | The lab PDF (`DATA BASE/Task/`) asks for queries on employee 107, and its result screenshots show a larger Oracle-style data set. The HR script has 50 employees with ids 1 to 50 | Medium: learners cannot reproduce the lab answers | Load the lab's schema, or state which schema each task uses |
| 6 | Image versions are not pinned | `image: mongo` and `image: mongo-express` have no tag | Medium: a new image can change the setup | Pin a tested version tag |
| 7 | The mongo-express connection string is not URL-encoded | `ME_CONFIG_MONGODB_URL` puts the username and password into a URL (`MongoDB.yaml`). The example file warns about `@`, `:` and `/` | Low to medium: a password with those characters breaks the connection | Encode the values in the Compose file, or document the limit in the README |
| 8 | The course deck numbering has a gap | Seven decks are in `DATA BASE/AIUB Course/` (numbered 1 to 5, 7 and 8). The README says "8 lectures" | Low: a learner may look for deck 6 | Add deck 6, or correct the README count |
| 9 | Typos in the Docker cheat sheet | `Docker/Docker.md`, last section: `docker compse` and `ymal` | Low: the copied command fails | Fix the spelling |
| 10 | The README clone URL may not match the repository name | The README clone URL uses a hyphen in the repository name (Data-Base). The git remote uses an underscore (Data_Base) | Low: the clone command may fail or redirect | Check the URL and update the README |
| 11 | The `Oracle-XE` resource is a one-line file, not a folder | `DATA BASE/Oracle-XE` is a file that reads `OracleXE 10g`. The README calls it a folder of setup materials | Low: the learner finds no setup steps | Add the setup notes, or correct the README row |
| 12 | No licence | No LICENSE file in the repository | Medium: reuse rights for the content are not stated | Add a licence, or state the reuse terms |
| 13 | No automated checks | No test, lint or build configuration exists. Checks are manual | Low for a learning repository | Not applicable until code exists (see [Docs as Code](../01-docs-as-code/README.md)) |

**Evidence:** `DATA BASE/HR.sql`, `Docker/How to install mongo /MongoDB.yaml`, `Docker/Docker.md`, `README.md`, `DATA BASE/Oracle-XE`, `DATA BASE/Task/`, `DATA BASE/AIUB Course/`, `git remote`
