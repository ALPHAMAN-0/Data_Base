# 11. Risks and technical debt

Each risk comes from a file in the repository. Each has a suggested mitigation.

| # | Risk | Evidence | Suggested mitigation |
|---|------|----------|----------------------|
| 1 | The HR script may not run on the database named in the README | `DATA BASE/HR.sql` uses `CREATE DATABASE` and `USE`. Oracle XE and PostgreSQL do not accept these as written (inferred). The README lists Oracle XE first. | Add a version for each target database, or name one target in the README |
| 2 | The lab task does not match the HR data | `DATA BASE/Task/` asks for queries on an Oracle-style employee table (for example employee 107). The HR schema has 50 employees with ids 1 to 50. | Load the lab's schema, or state which schema each task uses |
| 3 | The HR script cannot run twice | It starts with `CREATE DATABASE HR` and `CREATE TABLE` with no `IF NOT EXISTS` or drop step | Add drop statements, or a note that the learner must drop the database first |
| 4 | MongoDB data is lost when the container is removed | `Docker/How to install mongo /MongoDB.yaml` declares no volume | Add a named volume for the MongoDB data directory (the data directory of the official image) |
| 5 | mongo-express UI may have no login | The Compose file sets no UI login variable and the UI is published on host port 8081 (inferred from the image defaults, not verified) | Set the mongo-express basic-auth variables, or bind the port to 127.0.0.1 |
| 6 | Image versions are not pinned | `image: mongo` and `image: mongo-express` have no tag | Pin a tested version tag |
| 7 | The mongo-express URL is not URL-encoded | `ME_CONFIG_MONGODB_URL` puts the username and password in a URL. The example env file warns about the characters @, colon and slash | Encode the values, or document the limit in the README |
| 8 | The `Oracle-XE` resource is not a folder | The README lists the DATA BASE Oracle-XE folder with setup materials. The path is a one-line file that reads `OracleXE 10g` | Add the setup notes, or correct the README row |
| 9 | Typos in the Docker cheat sheet | `Docker/Docker.md` has `docker compse` and `ymal` in its last section | Fix the spelling |
| 10 | The README clone URL may not match the repository name | README uses the name Data-Base with a hyphen. The repository is named Data_Base with an underscore | Check the URL and update it |
| 11 | No license | No LICENSE file in the repository | Add a license, or state the reuse terms |
