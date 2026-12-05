# atonce

**Repos:** `atonce-one/atonce-service`, `atonce-one/atonce-landing`

**Watch:** `requested` (only PRs that ask Kirill for a review)

## Stack
Python backends and TypeScript frontends in the `atonce-service` monorepo; `atonce-landing` is the marketing site.

## AGENTS.md files
The root `AGENTS.md` of each repo. In `atonce-service`, only `workflow-ui/`, `admin-panel-ui/`, `packages/ui/` and `design-systems/<name>/` also have one.

## Layers
- ARCH-1: API router → Service → Repository / Store. A feature module reaches another only through its Service ABC.
- DB-1: SQL and ORM queries live only in Repository or Store classes. Routers, services, workers and helpers never build or run a query.
- ARCH-3: wiring lives in `dependencies.py`. No `@lru_cache()` singletons.
- ARCH-4: `SQLAlchemyError` and driver errors never reach a router or the client.

## Runtime and shared state
- Every backend is a Railway service that can run several replicas.
- `workflow-worker` and `search-worker-backend` consume Redis streams through consumer groups. A stream entry can be reclaimed from a stalled worker, and a run can be taken over after its lease expires.
- The shared state is in Postgres, Redis, MinIO and OpenSearch.
- Inputs that get delivered again: domain events can be redelivered, the homeserver retries Matrix appservice transactions, and agents can repeat a tool call.

## Where AGENTS.md disagrees
None known yet. Add one here when a review finds it.

## Where bugs hide
- Stream consumers and run leases: what happens when an entry is processed twice (CONC-3).
- Repository boundaries: queries creeping into services or workers (DB-1).
