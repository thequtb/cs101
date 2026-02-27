# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is a Django educational project ("CS101") with a single `sample` app (Notes CRUD). All source lives under `django_app/`.

### Services

| Service | How to start |
|---------|-------------|
| PostgreSQL | `sudo pg_ctlcluster 16 main start` (must be running before Django) |
| Django dev server | `cd django_app && source venv/bin/activate && python manage.py runserver 0.0.0.0:7777` |

### Database

- PostgreSQL database `cs101_db`, user `cs101_owner`, password `bismillah`, on `127.0.0.1:5432`.
- DB and user are created via `django_app/create_db.sql`; pg_hba entry added via `django_app/setup_pg_hba.sh`.
- Run `python manage.py migrate` after any model changes.

### Key gotchas

- The `sample` app has no checked-in migrations. You must run `python manage.py makemigrations sample` before `migrate` on a fresh setup.
- There is no linter or test runner configured in the repo. The closest check is `python manage.py check`.
- The admin superuser is not created automatically; use `python manage.py createsuperuser --noinput` with `DJANGO_SUPERUSER_USERNAME`, `DJANGO_SUPERUSER_EMAIL`, and `DJANGO_SUPERUSER_PASSWORD` env vars.
- See `django_app/README.md` for general usage commands (in Russian).
