# Deploy

Both repos deploy via GitHub Actions on push to `main`, over SSH to the same production host (`secrets.SSH_HOST`), each restarting its own systemd service. There is no staging CI/CD pipeline defined — only `main` triggers a deploy.

## Backend (`USPolis-Admin-Backend/.github/workflows/ci_cd.yml`)

1. **CI** — checkout, set up Python 3.12 (no test/lint step is currently wired into this workflow — see [Backend](Backend) for how to run `mypy`/`ruff`/`pytest` locally/manually).
2. **CD** (needs CI to pass) — SSH into the host and:
   ```bash
   cd /diskb/home/backend
   git pull origin main
   poetry install --without test,dev
   bash scripts/install_playwright_chromium.sh
   sudo systemctl restart uspolis-backend.service
   ```
   `scripts/install_playwright_chromium.sh` installs/refreshes the Chromium build Playwright needs (used by the Janus/Júpiter crawlers) into `.playwright-browsers/`, skipping the download if the expected revision is already present.

The service runs via `python wsgi.py` (see `wsgi.py` — binds `server.app:app` with uvicorn, reads `PORT`/`ENVIRONMENT` from `server/config.py`, and only enables `--reload` and the local TLS certs under `./certs` in `development`/`staging`).

## Frontend (`USPolis-Admin-Frontend/.github/workflows/ci_cd.yml`)

1. Checkout, set up Node 20, `yarn install --frozen-lockfile`
2. Build the Vitepress end-user docs site (`yarn docs:build`) and move its output into `public/docs` so it ships as part of the app build
3. `yarn build`, with `VITE_*` secrets injected as build-time env vars (`VITE_USPOLIS_API_ENDPOINT`, `VITE_REDIRECT_URI`, `VITE_GOOGLE_AUTH_CLIENT_ID`, `VITE_USPOLIS_DOCS_URL`, `VITE_ENVIROMENT`)
4. Over SSH: wipe the old `/var/www/html/docs/*` and `/diskb/home/frontend/*`
5. `scp` the new `build/*` to `/diskb/home/frontend`
6. Over SSH: copy `build/docs/*` into `/var/www/html/docs/` (served separately from the SPA build) and clean up
7. `sudo systemctl restart uspolis-frontend.service`

Both workflows authenticate over SSH with a username/password pair (`SSH_USER`/`SSH_PASSCODE`) rather than keys, via `appleboy/ssh-action` / `appleboy/scp-action`.

## Database backups

Production Postgres is backed up independently of the app deploys — see [Backup](Backup) for the pgBackrest/rclone/msmtp/cron setup.

## Operational notes

- Neither workflow runs the test suite or lint before deploying — treat a green PR review/local `pytest`+`mypy`/`ruff` (backend) or `yarn lint` (frontend) as the actual quality gate before merging to `main`, since CI won't catch regressions for you.
- Both services are systemd units on the same host, restarted independently — a backend deploy doesn't restart the frontend and vice versa.
- If you need to change deploy behavior, the source of truth is each repo's `.github/workflows/ci_cd.yml` — update this page if you change it.
