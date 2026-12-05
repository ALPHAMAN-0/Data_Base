# 8. Crosscutting concepts

| Concept | How the repository handles it |
|---------|-------------------------------|
| Authentication | MongoDB root user is created from `MONGO_ROOT_USERNAME` and `MONGO_ROOT_PASSWORD`. mongo-express logs in with the account in `ME_MONGO_USERNAME` and `ME_MONGO_PASSWORD`. The Compose file sets no mongo-express UI login variables. |
| Configuration | Environment variables only. The Compose file uses `${VAR:?message}`, so a missing value stops the start with a message that names the variable. |
| Secrets | Real values stay in a local env file that git ignores. The `.gitignore` file ignores the .env files and keeps `Docker/How to install mongo /.env.example`. The example values are placeholders (`change-me`). |
| Validation | The SQL script relies on database constraints: primary keys, foreign keys, `NOT NULL` and `UNIQUE` on `employees.email`. No application validation exists. |
| Persistence | SQL data lives in the database the learner loads the script into. MongoDB data has no declared volume (see [section 7](07-deployment-view.md)). |
| Error handling | Not applicable: no application code. Compose errors are shown by Docker. |
| Logging | Not applicable: no application code. `Docker/Docker.md` lists `docker logs` for containers. |
| Internationalisation | Not applicable: content is English. |
| Documentation | Markdown files and Mermaid diagrams (see [docs index](../README.md)). |
