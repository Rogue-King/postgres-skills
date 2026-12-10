# PostgreSQL Performance Skill

One agent skill for PostgreSQL query diagnosis, schema and index review, and server-side tuning. Works with standalone or hosted PostgreSQL. It contains Markdown references only and does not connect to a database by itself.

## Install with Pi

```sh
pi install git:github.com/Rogue-King/postgres-skills
```

Reload Pi if it is already running, then use `/skill:postgres-performance` or ask about a PostgreSQL performance problem.

## Upstream sources

The [skill entry point](skills/postgres-performance/SKILL.md) combines the workflows. Its reference material is imported from the sources below under the [MIT license](LICENSE):

- [Supabase Postgres Best Practices](https://github.com/supabase/agent-skills/tree/c9be0e931b7930f7d02126d04774d904c381e7d7/skills/supabase-postgres-best-practices) — query, schema, pooling, concurrency, and RLS guidance.
- [oakoss PostgreSQL Tuning](https://github.com/oakoss/agent-skills/tree/85e3a3919d9e0ec7f7302a5143ec4b3e66f5f6ad/skills/postgres-tuning) — deeper query-plan, I/O, indexing, and maintenance guidance. Upstream declares MIT in the skill metadata and repository README.

The commit links record which reference text was imported. To refresh the references, use each upstream's default branch and update the provenance links.
