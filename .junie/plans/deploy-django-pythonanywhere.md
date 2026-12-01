---
sessionId: session-261201-163224-o434
---

# Requirements

### Overview & Goals
Deploy the Django admin/API in this repository to PythonAnywhere, with beginner-friendly steps the user can follow. First verify it at the default `*.pythonanywhere.com` address.

### Scope
- **In scope:** deploy this Django backend, configure its WSGI app and virtualenv, set production secrets/database, run migrations, create an admin login, configure static and uploaded images, and verify the site/API.
- **Assumption:** the separate Express/public frontend mentioned in existing docs is not in this repository and stays on its current host; after backend deployment, update its Django API URL and matching API key if it is in use.
- **Out of scope:** deploy or migrate the separate frontend, purchase/configure a custom domain, or redesign the Django app.

### Acceptance Criteria
- The PythonAnywhere site loads with production `DEBUG=False` and the correct allowed host.
- The admin panel is accessible to the user, and event records can be persisted.
- Static assets and uploaded event/gallery/hero images load correctly.
- The API returns unauthorized without a key and serves expected content with the configured `SITE_API_KEY`.

# Technical Design

### Current Implementation
- The repository previously pinned Django `>=4.2,<5.0`; it now pins Django `>=5.2,<5.3` and includes Pillow for its `ImageField`s. `afronative/settings.py` explicitly sets `BigAutoField`, matching the existing migrations. `afronative/wsgi.py` exposes `application`; settings default to SQLite, parse non-SQLite `DATABASE_URL` values as PostgreSQL, configure WhiteNoise/static files, and use Cloudinary when `CLOUDINARY_URL` is set.
- `afronative/urls.py` routes the admin using `ADMIN_URL` and the API under `/api/v1/`. `events/api.py` requires an `X-API-Key` matching `SITE_API_KEY`; `events/models.py` stores event, gallery, and hero images as `ImageField`s.
- `DEPLOYMENT.md` and `DEPLOYMENT_GUIDE.md` describe Render/Vercel, not PythonAnywhere. PythonAnywhere’s Django guide uses Manual Configuration, a dashboard WSGI file, a virtualenv, and an explicit static-files mapping; its dashboard WSGI file is distinct from `afronative/wsgi.py`.

### Key Decisions
- Use PythonAnywhere’s managed WSGI interface and a version-compatible virtualenv; do not use the Render `Procfile`/Gunicorn startup command.
- Upgrade Django to 5.2 LTS and use Python 3.13, which is available in the user's PythonAnywhere account and supported by Django 5.2.
- Use the project's SQLite fallback for the fresh initial deployment; the user chose not to preserve existing database records, and no local SQLite database was found.
- Configure Cloudinary for durable uploads where available, since the project’s image fields and API expect uploaded media URLs. Keep all secrets out of Git and chat.

### Proposed Changes
1. Prepare repository access and confirm PythonAnywhere account/database capabilities; back up any existing database and identify any records/images that must be carried over.
2. Create the PythonAnywhere web app using Manual Configuration, select a Python version compatible with the project dependencies, create and attach a virtualenv, and install `requirements.txt`.
3. Set the project path and `DJANGO_SETTINGS_MODULE=afronative.settings` in PythonAnywhere’s dashboard WSGI file. Load the project `.env` before Django initializes, with production values for `SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS`, `ADMIN_URL`, `DATABASE_URL` when applicable, `CLOUDINARY_URL`, `SITE_API_KEY`, and `CSRF_TRUSTED_ORIGINS`.
4. Run migrations and create the Django superuser. Run `collectstatic` and map `/static/` to the absolute `staticfiles` directory in the Web tab; reload the web app.
5. Verify the root page, admin login, static assets, image upload/display, and API-key behavior. If the external frontend is active, point its `DJANGO_API_URL` to the deployed `/api/v1/site-content/` endpoint and keep its `SITE_API_KEY` in sync.

### Risks
- Verify third-party dependencies and project checks after the Django 5.2 LTS update.
- The project ignores `db.sqlite3` in `.gitignore`, so database contents do not arrive with a Git clone; this deployment intentionally starts fresh.
- Local media storage is not the recommended production choice; confirm Cloudinary configuration and test an upload before relying on images.

# Testing

### Validation Approach
- Before deployment, run the existing Django checks and `events` API tests in the configured virtualenv.
- After reload, check the root page and admin URL in a browser; confirm a static admin asset loads and sign in with the created superuser.
- Check `/api/v1/site-content/` without `X-API-Key` (expect `401`) and with the matching key (expect `200` and the expected published-content JSON).
- Upload or verify an image through Django admin and confirm the resulting image URL loads; review PythonAnywhere error logs if any check fails.

# Delivery Steps

### ✓ Step 1: Prepare the project and hosting prerequisites
The deployment inputs and database path are ready before the PythonAnywhere web app is created.
- GitHub access is confirmed (`origin` is reachable); the PythonAnywhere username is `Code123`, and the account screenshot lists Python 3.13.
- The user chose a fresh database; no local `db.sqlite3` exists, so use the project's SQLite fallback and do not import records.
- The user approved Django 5.2 LTS; the dependency update is installed locally, `manage.py check` passes, all 12 `events` API tests pass with a temporary SQLite override, and `makemigrations --check --dry-run` reports no changes.
- The local `.env` selects PostgreSQL, but that database is not the selected fresh-deployment path. For PythonAnywhere, omit `DATABASE_URL` or set it to `sqlite:///db.sqlite3`; do not copy the existing database URL or expose its credentials.
- Confirm required secrets privately: `SECRET_KEY`, `SITE_API_KEY`, and `CLOUDINARY_URL` if using Cloudinary; do not commit or paste secrets into chat.

### ✓ Step 2: Create the PythonAnywhere Django web app
The Django project is present in the account, dependencies are installed, and PythonAnywhere has a WSGI web app attached to its virtualenv.
- Clone or upload the project so the home folder contains `manage.py` and the `afronative` package.
- Create a virtualenv with the selected compatible Python version and install the repository’s `requirements.txt` into it.
- Create a PythonAnywhere web app with Manual Configuration, attach that virtualenv, set the source/working directory, and configure the dashboard WSGI file to import `afronative.settings` from the project path.

### ✓ Step 3: Configure production settings and initialize Django
The deployed app uses production settings, has a working database schema, and has an admin account.
- Load the project `.env` from the PythonAnywhere dashboard WSGI file before Django startup; set `DEBUG=False`, the PythonAnywhere hostname in `ALLOWED_HOSTS`, and the required secret, admin-path, database, image-storage, API-key, and trusted-origin values.
- Apply database migrations and create a Django superuser from a PythonAnywhere console.
- Import backed-up application data if needed and confirm the selected database and Cloudinary configuration work from the hosted environment.

### * Step 4: Publish static files and verify the live app
The live PythonAnywhere URL serves the admin, static assets, images, and authenticated content API successfully.
- Run `collectstatic`, map `/static/` to the absolute `staticfiles` path in the PythonAnywhere Web tab, and reload the app.
- Verify the root page, admin login, admin styling, and an event or gallery image upload/display.
- Check the API response with and without `X-API-Key`; if the separate Express frontend is active, update its Django endpoint URL and matching `SITE_API_KEY`.