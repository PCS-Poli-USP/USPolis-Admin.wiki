# Backend

The [USPolis-Admin-Backend](https://github.com/PCS-Poli-USP/USPolis-Admin-Backend) repository is the API for the USPolis Admin and Mobile systems: classroom/room allocation, scheduling, and academic management for USP. Built with **FastAPI** + **SQLModel**/SQLAlchemy on **PostgreSQL**, **Python 3.12+**, managed with **Poetry**.

For local setup steps, see [Setup the environment](Setup-the-enviroment). For the full data model, see [Database and Models](Database-and-Models).

## Running it

```bash
uvicorn server.main:app --reload --port 8080   # simple run
python wsgi.py                                  # dev-mode run (server.app:app, honors ENVIRONMENT for reload/TLS certs in ./certs)
```

The API is served under the root path `/api` (docs at `/api/docs`). Environment config lives in `server/config.py`, loaded from `.env` (selects which environment) plus one of `.env.dev` / `.env.stage` / `.env.prod`.

## Lint / type-check / test

```bash
mypy server            # strict: disallow_untyped_defs, disallow_incomplete_defs, warn_return_any, ...
ruff check server
ruff format server

pytest                 # full suite, needs a real Postgres test DB, truncated after every test
```

Tests require `TEST_DATABASE_URI` / `TEST_DATABASE_NAME` / `TEST_ALEMBIC_URL` in `.env`. Alembic migrations auto-apply to the test DB at session start. Run each test file only once per session — parallel/duplicate runs against the same DB will collide.

## Route tiers — the authorization boundary lives in routing

Routes are organized into top-level routers mounted in `server/app.py`, each corresponding to a distinct auth level enforced via FastAPI dependencies from `server/deps/authenticate.py`:

| Router | Auth level | Dependency |
|---|---|---|
| `server/routes/health` | API-key authenticated health checks | `health_token_authenticate` |
| `server/routes/public` | No-auth or optional-auth | `public_authenticate` (attaches a user if a token/cookie is present, never raises) |
| `server/routes/authenticated` | Any logged-in user | `authenticate` / `UserDep` |
| `server/routes/restricted` | Logged-in user who is admin **or** belongs to at least one group | `restricted_authenticate` |
| `server/routes/admin` | Admin only | `admin_authenticate` |
| `server/routes/dev` | Only mounted when `CONFIG.environment == "development"` | — |

Auth accepts either a Google OAuth bearer token (`google_token_authenticate`, validated via `server/services/auth/authentication_client.py`) or a session cookie (`server/repositories/user_session_repository.py`). Building-scoped endpoints additionally use `building_authenticate`/`BuildingDep`, which checks the `building_id` header against the user's assigned buildings unless they're admin.

In tests/dev, real auth can be swapped out: `server/deps_overrides.py` overrides `authenticate` with `server/mocks/deps/authenticate_mock.py` when `CONFIG.override_auth` is set.

## Role-based permissions (migration in progress)

Beyond the coarse route tiers above, fine-grained resource permissions are being layered on via `server/models/database/base_permission_db_model.py` (`BasePermission`): a permission row is tied to a `role_id` (required FK to `Role`) and records `granted_at`/`granted_by_id`. There's no direct user-level grant — users gain permissions only indirectly, by being assigned a `Role` through `user_role_db_model.py` (`UserRole`). Concrete permission tables (`building_permission_db_model.py`, `classroom_permission_db_model.py`, `course_permission_db_model.py`) extend `BasePermission`, each scoping it to one resource.

This is replacing the older `Group`-based model (`server/models/database/group_db_model.py` + link tables). Both systems currently coexist — every resource permission checker under `server/services/security/*_permission_checker.py` checks `Group` membership **or** `Role`/`Permission`. Dropping `Group` entirely is a deferred future phase; don't assume it's gone. See [Database and Models](Database-and-Models) for the current model list.

## Layering

- **`server/models/database/`** — SQLModel table models (persistence layer), plus link/association tables (`*_link.py`) for many-to-many relations.
- **`server/models/http/`** — request/response (API) models, separate from DB models.
- **`server/repositories/`** — one repository per aggregate, encapsulating all DB queries/writes for that model. Routes and services go through repositories rather than querying `Session` directly.
- **`server/services/`** — cross-cutting or external-integration logic:
  - `auth/` — Google OAuth + session handling
  - `email/` — outbound mail
  - `security/` — the permission-checker layer described above
  - `janus_crawler/` and `jupiter_crawler/` — scrapers that pull course/class data from USP's Janus and Júpiter systems
  - top-level services like `conflict_checker.py` (schedule/allocation conflict detection) and `occupance_reports_service.py`
- **`server/deps/`** — FastAPI dependency providers: `authenticate.py`, `session_dep.py` (DB session), `pagination_dep.py`, `interval_dep.py`, `conflict_checker.py`, `owned_building_ids.py`, `permission_index_dep.py`, `google_auth_dep.py`, and `repository_adapters/` (wiring repositories into route dependencies).
- **`server/exceptions/`** — shared exception types (e.g. `database_exceptions.py`).
- **`server/utils/enums/`** — shared enums (allocation, reservation, recurrence, week day, event/class types, etc.) used across models, services and routes.
- **`server/mocks/`** — mock deps/services used in tests and `OVERRIDE_AUTH` dev mode.
- **`server/scripts/`** — `initial_data.py` (seeds first superuser, etc.) and `pre_start.py`.
- **`migrations/`** — Alembic migrations against `SQLModel.metadata`. Any new DB model must be imported in `server/db.py` for autogenerate to see it.

## Database session & engine

`server/db.py` builds the SQLAlchemy engine from `CONFIG.db_uri`/`CONFIG.db_database` and imports every DB model module so metadata is fully registered. `get_db()` / `server/deps/session_dep.py` provide the per-request `Session`.

## Data ingestion

Class/subject data is populated primarily via web scraping of **public** data from USP's [Júpiter Web](https://uspdigital.usp.br/jupiterweb/jupDisciplinaBusca?tipo=D&codmnu=6755) (subjects/classes) and [Janus Web](https://uspdigital.usp.br/janus/componente/disciplinasOferecidasInicial.jsf) (offered classes), via `server/services/jupiter_crawler/` and `server/services/janus_crawler/`. Curriculum/course-grid data is a newer, ongoing addition on top of that.

## Tests layout

- `tests/api/{public,authenticated,restricted,admin}/` mirror the route tiers.
- `tests/integration/{repositories,services}/`, `tests/unit/{models,services,utils}/`, `tests/e2e/`, `tests/performance/`.
- `tests/factories/` — `model/` (SQLModel factories via Faker), `request/`/`response/` (API payload factories), `base/` (shared factory base classes).
- `tests/conftest.py` wires a `TestClient` against `server.app.app`, runs Alembic migrations once per session, and truncates+resets all tables after each test.

## Deploy

See the [Deploy](Deploy) page for how this repo ships to production.
