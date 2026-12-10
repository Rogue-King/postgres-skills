---
name: postgres-performance
description: Diagnose and improve PostgreSQL performance, including slow queries, EXPLAIN plans, indexes, schema and SQL changes, connection pooling, lock contention, autovacuum, memory, checkpoints, and PostgreSQL 18 async I/O. Use when reviewing Postgres changes or investigating a performance regression on self-hosted or managed Postgres.
license: MIT
---

# PostgreSQL Performance

## Diagnose before tuning

1. Confirm the Postgres major version, hosting constraints, workload, and symptom. Set a baseline with the relevant latency, throughput, error, or resource metrics. Use read-only diagnostics first. If no database access is available, ask for redacted plans and metrics rather than guessing.
2. For slow queries, start with [pg_stat_statements](references/supabase/monitor-pg-stat-statements.md) when enabled. Compare total time, per-call time, and call count over a representative interval. If many queries slowed down together, check waits, locks, pool saturation, and I/O before changing SQL.
3. Inspect the plan with [EXPLAIN](references/supabase/monitor-explain-analyze.md) and use the [operator analysis guide](references/oakoss/query-plan-analysis.md) for row estimate errors, repeated work, and spills. Start with plain EXPLAIN. EXPLAIN ANALYZE actually executes the statement; use representative staging data for writes and get approval before potentially expensive execution in production.
4. Change one thing at a time. Compare runtime, buffers, and workload metrics under comparable conditions; a lower planner cost is not proof of a speedup. Account for locking, write overhead, and rollback before proposing a production change.

## Read only the references that fit

| Problem | Start here |
| --- | --- |
| Indexes, access patterns, schema, migrations, RLS, or SQL review | [Supabase rule index](references/supabase/_sections.md); read only the matching rule files in that directory |
| Connection limits, pooling, or lock contention | [Pooling](references/supabase/conn-pooling.md), [short transactions](references/supabase/lock-short-transactions.md), and [advanced pooling and query patterns](references/oakoss/pooling-and-patterns.md) |
| Dead tuples, vacuum pressure, index bloat, or write overhead | [Vacuum and analyze](references/supabase/monitor-vacuum-analyze.md) and [indexing and bloat](references/oakoss/indexing-and-bloat.md) |
| I/O saturation, checkpoints, memory, or PostgreSQL 18 AIO | [I/O and storage tuning](references/oakoss/aio-tuning.md), after checking version and platform support |

The references are examples, not production defaults. Don't infer a missing index from a sequential scan, bloat from dead tuples alone, or a memory problem from a cache-hit ratio alone. Confirm parameter names, defaults, extension availability, and restart requirements against the [PostgreSQL manual](https://www.postgresql.org/docs/) for the deployed major version. Don't apply DDL, global settings, restarts, or disruptive maintenance without approval.
