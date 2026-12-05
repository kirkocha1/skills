# moneysheets

**Repos:** `moneysheets/moneysheets`, `moneysheets/moneysheets_infra`

**Watch:** `all` (every open PR that is not a draft and not Kirill's own)

## Stack
A monorepo with one folder per service under `services/`:
- `moneysheets/`: Django 5 backend, Python 3.11, Poetry, pytest with `django.test.TestCase`, RQ jobs. It syncs bank transactions from GoCardless, Quiltt and Revolut into users' Google Sheets.
- `moneysheets-mcp/`: a FastMCP server that calls the Django API over HTTP (`/v1/api/...`).
- `moneysheets-ui/`: Next.js 16 with the App Router, React 19, TypeScript in strict mode, React Query, next-intl, CSS Modules and Radix.
- `moneysheets-ui-nginx/`: the Nginx proxy in front of the UI.

Black, Ruff (`PLC0415` forbids function-level imports, `PLW0603` forbids `global`), ESLint and `tsc --noEmit` run in CI. Their findings show in the check runs.

## AGENTS.md files
Only the root `AGENTS.md`. `CLAUDE.md` includes it. `.clinerules` repeats a few of its rules.

## Layers
- ARCH-1: `api.py` (views) → `service.py` (services) → gateways in `src/integrations/` (provider APIs) and the Django ORM (persistence).
- Code is grouped in feature modules under `src/money_sheets/<feature>/`, each with `api.py`, `service.py` and `types.py`. AGENTS.md wants files kept under about 300 lines.
- DB-1: ORM queries live in services, gateways and model code. AGENTS.md also allows a trivial model query in `api.py`.
- ARCH-4: the integration layer returns `Result[T]` from `integrations/utils.py` in place of raising.
- ARCH-5: AGENTS.md also forbids ORM objects crossing service → API. DTOs live in `types.py`.
- FE-6: the design system is `services/moneysheets-ui/src/components/ui/`, and the tokens are the CSS custom properties in `globals.css`.
- FE-8: the i18n layer is next-intl.

## Runtime and shared state
- `ms-api`: gunicorn with 3 gevent worker processes per Railway replica. In-process state therefore exists at least 3 times per replica, and requests interleave inside one process.
- `ms-worker`: `rqworker default scheduler` plus `rqscheduler`, both started in every worker replica. rq-scheduler takes a Redis lock so that only one is active. A job can still run twice after a timeout (`DEFAULT_TIMEOUT` 360 s) or a re-enqueue. Results are tracked in `TransactionScheduleHistory`.
- `ms-mcp`: stateless, and calls `ms-api`.
- `moneysheets-ui`: the Next.js server, plus browser tabs.
- Shared state:
  - Postgres.
  - Redis: RQ queues and the Django cache.
  - S3 through django-storages.
  - Each user's Google Sheet. `add_transactions_to_sheet` reads the rows, deletes by row number, then inserts at the top, with no lock around it. Two writes overlap when there is more than one `ms-worker` replica, when an admin sync from `admin_subscribed_user.py` runs inline in `ms-api`, or when the user edits the sheet mid-sync. A PR that touches sheet writes must not make this worse (CONC-1).
- Webhooks the provider may redeliver: `api/v1/gocardless_callback/` and `api/v1/revolut/merchant/order/events/`.
- Migrations run once per deploy as `ms-api`'s pre-deploy command, while the previous version keeps serving. DB-2 (expand / contract) is therefore mandatory, as `DEPLOYMENT.md` says.

## Where AGENTS.md disagrees
These are known. Report them under **Disagrees with AGENTS.md** only for code that the diff adds or changes:
- ARCH-3 vs "Important Patterns": services and gateways are singletons through `get_instance()` class methods, and tests call `get_instance()`.
- ARCH-1, ARCH-2 and DB-1 vs "Architecture & Layering": a layer may be skipped when it would only pass calls through, or for performance. A view may then call a gateway or run a simple model query directly.

## Where bugs hide
- Amounts and currencies: money parsed or summed as float, and currencies mixed (GEN-8).
- Transaction identity: provider transaction ids, the synthetic ids for pending transactions, and the pending → booked transition. Duplicate or lost rows in the sheet show up here (CONC-3).
- Scoping: every API v2 and MCP endpoint filters by the authenticated user or API token (GEN-9).
- Provider branches: `if account.provider == BankingProvider.GOCARDLESS` / `QUILTT` handled for every provider, with no provider forgotten.
- Webhooks: signature checks, and handling the same delivery twice.
