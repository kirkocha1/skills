# Database rules

Applies when the diff touches models, migrations, queries (ORM or raw SQL) or transactions. Examples name Django and SQLAlchemy; the rules hold for any ORM.

- **DB-1** Queries live only in the persistence layer the project profile names (Repository / Store classes, gateways, model managers). Handlers, helpers and templates never build or run a query.
- **DB-2** Migrations are backward-compatible with the version still serving traffic while they run (expand / contract). Add a nullable column or a new table first, backfill and switch reads and writes in a later deploy, drop or rename last. Flag a migration that drops, renames or tightens (`NOT NULL`, new constraint) a column that the code currently in production still uses.
- **DB-3** No N+1 queries. Flag a query or lazy relation access inside a loop, a serializer or a template; load the relation with a join or batch (`select_related` / `prefetch_related`, `selectinload`, `WHERE id IN`).
- **DB-4** Writes that must succeed together run in one transaction. Nothing slow or external runs inside it: no HTTP calls, no queue publishes, no emails. Enqueue jobs and send events after commit (`transaction.on_commit`, an outbox), or a rollback leaves a job pointing at data that never existed.
- **DB-5** Invariants live in the database, not only in application code: `NOT NULL`, unique, foreign key and check constraints for every rule that must never be broken. A uniqueness check done in Python (`if not exists: create`) without a unique constraint is a finding.
- **DB-6** New filter, join and sort columns on tables that grow (transactions, events, logs) have an index. On a large table, an index is built without locking writes (`CREATE INDEX CONCURRENTLY`, `AddIndexConcurrently` in a non-atomic migration).
- **DB-7** No unbounded reads. A list endpoint or job that reads rows per user or per time range is paginated, limited, or iterates in chunks (`.iterator()`, keyset pagination); never `.all()` into memory on a table that grows.
- **DB-8** Data migrations use the historical model (`apps.get_model`), not imports from the app's `models.py`, are safe to run twice, and say whether they can be reversed (`RunPython` with a reverse function, or `noop` stated on purpose).
