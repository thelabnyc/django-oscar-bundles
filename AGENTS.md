# AGENTS.md

`django-oscar-bundles` extends `django-oscar` with cart-triggered product bundle recommendations. It is a monorepo with a Python/Django backend (`server/oscarbundles/`) and a TypeScript/React dashboard frontend (`client/src/`).

## Development Commands

Run backend and frontend build commands via `docker compose` (tests require PostgreSQL; `test` service `WORKDIR` is `/oscarbundles/server`):

### Backend

```bash
# Run sandbox server on :8000 (starts PostgreSQL via depends_on)
docker compose run --rm --service-ports test uv run python manage.py runserver 0.0.0.0:8000

# Full tox test matrix (see server/tox.ini for environments)
docker compose run --rm test uv run tox

# Single-env tests
docker compose run --rm test uv run python manage.py test oscarbundles
docker compose run --rm test uv run python manage.py test oscarbundles.tests.test_api.TestClassName.test_method_name

# Type checking & linting (config in server/pyproject.toml)
docker compose run --rm test uv run mypy oscarbundles sandbox
docker compose run --rm test uv run ruff check .
docker compose run --rm test uv run ruff format .

# Management commands
docker compose run --rm test uv run python manage.py <command>
```

### Frontend & Translations

The client builds into `server/oscarbundles/static/oscarbundles/`. Rebuild statics after `client/` changes:

```bash
docker compose run --rm node webpack
docker compose run --rm node webpack --watch
docker compose run --rm node npm run lint
docker compose run --rm node npm test
make statics       # production webpack build
make translations  # update .po/.mo files (client + server)
```

## Architecture

### Core Models (`server/oscarbundles/models.py`)

- **BundleGroup**: container with configurable `bundle_type` (`BUNDLE_GROUP_TYPES` setting), `triggering_parents`, `suggested_parents`, and `is_active`.
- **ConcreteBundle**: fixed product recommendations triggered by a specific cart product.
- **UserConfigurableBundle**: range-based recommendations where the customer chooses a quantity from an Oscar `Range`.

### API (`server/oscarbundles/api/`)

`/api/bundles/i18n.js` is cached for 15 minutes (`cache_page` in `api/apps.py`; clear cache when testing translation changes). Endpoints:

- `/api/bundlegrouptypes/`
- `/api/bundlegroups/`
- `/api/concretebundles/`
- `/api/userconfigurablebundles/`
- `/api/products/<id>/concretebundles/`
- `/api/products/<id>/userconfigurablebundles/`

### Frontend (`client/src/`)

React SPA embedded in the Oscar dashboard (`bundles.tsx` entry point, `BundleGroupTable`, forms in `molecules/`). Uses `io-ts` for runtime API validation, `fp-ts` for functional error handling, and `lunr` for client-side search; tests live in `client/test/` and `__tests__/` (Jest + `@testing-library/react`).
