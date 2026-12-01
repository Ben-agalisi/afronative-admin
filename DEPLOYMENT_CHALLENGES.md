# AfroNative Admin Sites — Deployment Challenges & Solutions

## Table of Contents

1. [Overview](#overview)
2. [Challenge 1: Wrong Cloudinary Package Name](#challenge-1-wrong-cloudinary-package-name)
3. [Challenge 2: STATICFILES_STORAGE / STORAGES Conflict](#challenge-2-staticfiles_storage--storages-conflict)
4. [Challenge 3: Missing .env File](#challenge-3-missing-env-file)
5. [Challenge 4: Database Migrations on Render Free Plan](#challenge-4-database-migrations-on-render-free-plan)
6. [Challenge 5: ALLOWED_HOSTS Configuration](#challenge-5-allowed_hosts-configuration)
7. [Challenge 6: CSRF_TRUSTED_ORIGINS for Cross-Origin Frontend](#challenge-6-csrf_trusted_origins-for-cross-origin-frontend)
8. [Challenge 7: Admin Dashboard Text Visibility](#challenge-7-admin-dashboard-text-visibility)
9. [Challenge 8: Uncommitted Changes Not Deploying](#challenge-8-uncommitted-changes-not-deploying)
10. [Challenge 9: Supabase Connection String Setup](#challenge-9-supabase-connection-string-setup)
11. [Challenge 10: SITE_API_KEY Synchronization](#challenge-10-site_api_key-synchronization)
12. [Deployment Architecture](#deployment-architecture)
13. [Environment Variables Reference](#environment-variables-reference)
14. [Step-by-Step Deployment Checklist](#step-by-step-deployment-checklist)
15. [Troubleshooting Quick Reference](#troubleshooting-quick-reference)

---

## Overview

This document records every challenge encountered while deploying the **AfroNative Admin Sites** Django backend to **Render** and the Express frontend to **Vercel**, using **Supabase** as the PostgreSQL database and **Cloudinary** for image storage. Each challenge includes the error, root cause, and the exact fix applied.

---

## Challenge 1: Wrong Cloudinary Package Name

### The Error

```
ERROR: Could not find a version that satisfies the requirement cloudinary-storage>=0.3.0
ERROR: No matching distribution found for cloudinary-storage
```

Render's build step failed immediately during `pip install -r requirements.txt`.

### Root Cause

In `requirements.txt`, the Cloudinary storage package was listed as:

```
cloudinary-storage>=0.3.0
```

However, the actual PyPI package name is **`django-cloudinary-storage`**, not `cloudinary-storage`.

### The Fix

Updated `requirements.txt`:

```diff
- cloudinary-storage>=0.3.0
+ django-cloudinary-storage>=0.3.0
```

### Lesson Learned

Always verify package names on [PyPI](https://pypi.org/) before adding them to requirements. The `django-` prefix is common for Django-integration packages.

---

## Challenge 2: STATICFILES_STORAGE / STORAGES Conflict

### The Error

```
django.core.exceptions.ImproperlyConfigured: STATICFILES_STORAGE/STORAGES are mutually exclusive.
```

Gunicorn started but crashed immediately when loading Django's WSGI application.

### Root Cause

The `settings.py` file defined **both** the old Django setting (`STATICFILES_STORAGE`) and the new Django 4.2+ setting (`STORAGES`) simultaneously:

```python
# Old way (Django < 4.2)
STATICFILES_STORAGE = 'whitenoise.storage.CompressedManifestStaticFilesStorage'

# New way (Django 4.2+)
STORAGES = {
    'default': {...},
    'staticfiles': {...},
}
```

Django 4.2+ does not allow both to coexist.

### The Fix

Three changes in `afronative/settings.py`:

**1. Removed the old `STATICFILES_STORAGE` line entirely.**

**2. Updated the `STORAGES` block to use Whitenoise for staticfiles:**

```python
STORAGES = {
    'default': {
        'BACKEND': 'cloudinary_storage.storage.MediaCloudinaryStorage',
    },
    'staticfiles': {
        'BACKEND': 'whitenoise.storage.CompressedManifestStaticFilesStorage',
    },
}
```

**3. Added `WhiteNoiseMiddleware` to the middleware list:**

```python
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'whitenoise.middleware.WhiteNoiseMiddleware',  # Added here
    'django.contrib.sessions.middleware.SessionMiddleware',
    # ...
]
```

### What `staticfiles` Storage Does

The `staticfiles` storage backend controls how Django handles CSS, JavaScript, and admin assets during `collectstatic`:

- **Hashes filenames**: `custom-admin.css` → `custom-admin.7a8b9c0d.css` (forces browser cache invalidation)
- **Compresses files**: Creates `.gz` versions for faster delivery
- **Sets long cache headers**: Browsers cache files for a year since the hash changes with content

Whitenoise allows Django to serve these static files directly in production without needing Nginx or a separate static file server.

### Lesson Learned

Django 4.2+ migrated all storage settings into the unified `STORAGES` dictionary. The old `DEFAULT_FILE_STORAGE` and `STATICFILES_STORAGE` settings are deprecated and conflict with `STORAGES`.

---

## Challenge 3: Missing .env File

### The Error

Django was connecting to a local SQLite database (`db.sqlite3`) instead of the Supabase PostgreSQL database, even though `.env.example` contained the correct Supabase connection string.

### Root Cause

The project only had `.env.example` (a template file). Django's `settings.py` uses `python-dotenv` to load `.env`, but no actual `.env` file existed. Without it, Django fell back to the default SQLite configuration.

### The Fix

Created a `.env` file by copying the template:

```powershell
Copy-Item .env.example .env
```

Then filled in all the real credentials:

- `SECRET_KEY`: Generated via `python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"`
- `DATABASE_URL`: Copied from Supabase Dashboard → Project Settings → Database → Connection string → URI
- `CLOUDINARY_URL`: Built from Cloudinary dashboard credentials
- `SITE_API_KEY`: Generated via `python -c "import secrets; print(secrets.token_urlsafe(32))"`

### Lesson Learned

`.env.example` is a template for reference. You must always create an actual `.env` file with real values. The `.env` file should be in `.gitignore` to prevent committing secrets.

---

## Challenge 4: Database Migrations on Render Free Plan

### The Problem

Render's free plan does not include **Shell Access** (a paid feature on the Starter plan at $7/month). Without shell access, you cannot run `python manage.py migrate` directly on Render's servers.

### Root Cause

Django requires database migrations to create tables before the application can function. The standard workflow is to run migrations on the server after deployment, but Render's free plan blocks this.

### The Fix

Run all setup commands **locally** while pointing at the **Supabase database**:

**1. Ensure local `.env` has the Supabase connection string:**

```
DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@db.YOUR_PROJECT_REF.supabase.co:5432/postgres
```

**2. Install dependencies:**

```
pip install -r requirements.txt
```

**3. Create migrations (if models changed):**

```
python manage.py makemigrations
```

**4. Apply migrations to Supabase:**

```
python manage.py migrate
```

**5. Create admin superuser:**

```
python manage.py createsuperuser
```

**6. Collect static files:**

```
python manage.py collectstatic --noinput
```

**7. Commit and push:**

```
git add .
git commit -m "Run migrations and prepare for production"
git push
```

### Why This Works

Supabase is a shared cloud database. When you run `migrate` locally against Supabase, the tables are created in the cloud. Render connects to the same Supabase database and finds everything already set up.

### Lesson Learned

On free-tier hosting platforms without shell access, run all database operations locally against the production database. Every time you change models, repeat the `makemigrations` → `migrate` → `push` cycle.

---

## Challenge 5: ALLOWED_HOSTS Configuration

### The Confusion

`ALLOWED_HOSTS` was being confused with the admin URL path.

### Explanation

**`ALLOWED_HOSTS`** is a list of domain names/IPs that Django will accept HTTP requests from. It's a security check applied to **every request** to your entire site.

**For local development:**
```
ALLOWED_HOSTS=localhost,127.0.0.1
```

**For Render production:**
```
ALLOWED_HOSTS=localhost,127.0.0.1,your-app-name.onrender.com
```

**For custom domains:**
```
ALLOWED_HOSTS=localhost,127.0.0.1,api.afronative.com,www.api.afronative.com
```

### Lesson Learned

`ALLOWED_HOSTS` controls **which domains** can reach your server. The admin URL path (e.g., `afronative-admin/`) controls **where the admin panel lives**. They are completely different settings.

---

## Challenge 6: CSRF_TRUSTED_ORIGINS for Cross-Origin Frontend

### The Problem

The Express frontend runs on a different domain (Vercel) than the Django backend (Render). Django blocks cross-origin requests by default for security.

### The Fix

`CSRF_TRUSTED_ORIGINS` tells Django which external domains are allowed to make requests:

**For local testing:**
```
CSRF_TRUSTED_ORIGINS=http://localhost:3000
```

**For Vercel production:**
```
CSRF_TRUSTED_ORIGINS=https://your-frontend-app.vercel.app
```

**Multiple origins (comma-separated, no spaces):**
```
CSRF_TRUSTED_ORIGINS=http://localhost:3000,https://your-frontend-app.vercel.app
```

### Key Rules

- Always include `http://` or `https://` protocol prefix
- No trailing slashes
- No spaces after commas
- Localhost is only needed if you test locally against the deployed backend

### Lesson Learned

Each environment (local vs production) can have different `CSRF_TRUSTED_ORIGINS` values. Set them independently in your local `.env` and in Render's environment variables.

---

## Challenge 7: Admin Dashboard Text Visibility

### The Problem

The Django admin dashboard displays a welcome message over a dark background image. The default white text was nearly invisible against the dark navy gradient background.

### The Fix

In `static/admin/custom-admin.css`, changed all dashboard text from white to gold yellow (`#FFD700`):

```css
/* Dashboard index title - the "Welcome to AfroNative Admin" heading */
body.dashboard #content h1 {
    color: #FFD700 !important;
    text-shadow: 1px 1px 3px rgba(0, 0, 0, 0.8), 2px 2px 6px rgba(0, 0, 0, 0.6);
}
```

Also updated: breadcrumbs, footer text, site name, admin user badge, and header borders to use the gold yellow color scheme.

### Lesson Learned

When customizing admin themes with dark backgrounds, always test text contrast. Adding `text-shadow` improves readability even on lighter parts of background images.

---

## Challenge 8: Uncommitted Changes Not Deploying

### The Problem

Render continued to fail with the old `cloudinary-storage` error even after fixing `requirements.txt` locally.

### Root Cause

The fix was sitting as an **uncommitted change** on the local machine. Render deploys from the last committed and pushed code in the Git repository, not from uncommitted local changes.

### The Fix

```
git add requirements.txt
git commit -m "Fix cloudinary package name: cloudinary-storage -> django-cloudinary-storage"
git push
```

Render automatically detected the new push and started a fresh build with the corrected file.

### Lesson Learned

Render (and most hosting platforms) deploy from your Git repository. Any local change must be committed and pushed before it appears in production. Use `git status` to check for uncommitted changes before troubleshooting deployment errors.

---

## Challenge 9: Supabase Connection String Setup

### The Problem

The `DATABASE_URL` environment variable needed to be formatted correctly for Django's `dj_database_url` parser to work with Supabase.

### The Fix

Get the connection string from Supabase:

1. Go to [Supabase Dashboard](https://supabase.com/dashboard)
2. Select your project
3. Navigate to **Project Settings** → **Database**
4. Find **Connection string** → **URI** tab
5. Copy the full URI

Format:
```
postgresql://postgres:YOUR_PASSWORD@db.YOUR_PROJECT_REF.supabase.co:5432/postgres
```

Set in `.env`:
```
DATABASE_URL=postgresql://postgres:your-password@db.your-project-ref.supabase.co:5432/postgres
```

### Troubleshooting Connection Errors

If you get "could not connect to server":

1. Verify the connection string is correct
2. Check that the database password has no unescaped special characters
3. Ensure Supabase project's **IP Restrictions** allow your IP address
4. Test connectivity with: `python manage.py dbshell`

### Lesson Learned

Supabase uses standard PostgreSQL URIs. The `dj_database_url.parse()` function in Django automatically handles the parsing. Make sure `ssl_require=True` is set in production.

---

## Challenge 10: SITE_API_KEY Synchronization

### The Problem

The Django backend and Express frontend must share the exact same `SITE_API_KEY` value for API authentication to work.

### The Fix

Generate the key **once** and use it in **both** environments:

```powershell
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

Output example:
```
vX7kR9mP2nQ4wF6yH8jL0zB3cD5eG1aT
```

**Set in Django (Render environment variables):**
```
SITE_API_KEY=vX7kR9mP2nQ4wF6yH8jL0zB3cD5eG1aT
```

**Set in Express (Vercel environment variables):**
```
SITE_API_KEY=vX7kR9mP2nQ4wF6yH8jL0zB3cD5eG1aT
```

### Lesson Learned

Shared secrets must be identical across services. Generate once, copy everywhere. If they don't match exactly, the frontend cannot authenticate with the backend API.

---

## Deployment Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      Frontend (Vercel)                       │
│                                                              │
│  Express.js Server                                           │
│  Environment Variables:                                      │
│    - DJANGO_API_URL = https://your-app.onrender.com          │
│    - SITE_API_KEY = (shared secret)                          │
│    - NODE_ENV = production                                   │
└──────────────────────────┬──────────────────────────────────┘
                           │ HTTP API Requests
                           │ (with SITE_API_KEY header)
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                     Backend (Render)                         │
│                                                              │
│  Django + Gunicorn                                           │
│  Environment Variables:                                      │
│    - SECRET_KEY = (random key)                               │
│    - DATABASE_URL = (Supabase URI)                           │
│    - CLOUDINARY_URL = (Cloudinary URI)                       │
│    - SITE_API_KEY = (shared secret)                          │
│    - DEBUG = False                                           │
│    - ALLOWED_HOSTS = your-app.onrender.com                   │
│    - CSRF_TRUSTED_ORIGINS = https://your-app.vercel.app      │
│    - ADMIN_URL = afronative-admin/                           │
└──────────┬───────────────────────┬───────────────────────────┘
           │ PostgreSQL            │ Image Uploads
           ▼                       ▼
   ┌───────────────┐      ┌───────────────┐
   │    Supabase    │      │   Cloudinary   │
   │  (Database)    │      │  (Storage)     │
   └───────────────┘      └───────────────┘
```

---

## Environment Variables Reference

### Django Backend (Render)

| Variable | Description | How to Get It |
|---|---|---|
| `SECRET_KEY` | Django security key for encryption | `python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"` |
| `DATABASE_URL` | Supabase PostgreSQL connection | Supabase Dashboard → Settings → Database → Connection string → URI |
| `CLOUDINARY_URL` | Cloudinary image storage | Format: `cloudinary://API_KEY:API_SECRET@CLOUD_NAME` |
| `SITE_API_KEY` | Shared API key for frontend auth | `python -c "import secrets; print(secrets.token_urlsafe(32))"` |
| `DEBUG` | Debug mode | `False` for production |
| `ALLOWED_HOSTS` | Allowed domain names | `localhost,127.0.0.1,your-app.onrender.com` |
| `CSRF_TRUSTED_ORIGINS` | Trusted frontend origins | `https://your-app.vercel.app` |
| `ADMIN_URL` | Admin panel path | `afronative-admin/` |

### Express Frontend (Vercel)

| Variable | Description | How to Get It |
|---|---|---|
| `DJANGO_API_URL` | Django backend URL | Render dashboard → service URL |
| `SITE_API_KEY` | Shared API key (must match Django) | Same key generated for Django |
| `NODE_ENV` | Node environment mode | `production` |

---

## Step-by-Step Deployment Checklist

### Pre-Deployment

- [ ] Create `.env` file from `.env.example`
- [ ] Generate `SECRET_KEY` and set in `.env`
- [ ] Generate `SITE_API_KEY` and note it down
- [ ] Get Supabase connection string and set `DATABASE_URL`
- [ ] Get Cloudinary URL and set `CLOUDINARY_URL`
- [ ] Verify `requirements.txt` has correct package names
- [ ] Ensure `.env` is in `.gitignore`
- [ ] Run `python manage.py migrate` locally against Supabase
- [ ] Run `python manage.py createsuperuser` locally
- [ ] Run `python manage.py collectstatic --noinput`

### Render Deployment (Django Backend)

- [ ] Connect GitHub repository to Render
- [ ] Set build command: `pip install -r requirements.txt`
- [ ] Set start command: `gunicorn afronative.wsgi`
- [ ] Add all environment variables in Render settings
- [ ] Verify deployment logs for errors
- [ ] Test admin login at `https://your-app.onrender.com/afronative-admin/`

### Vercel Deployment (Express Frontend)

- [ ] Connect GitHub repository to Vercel
- [ ] Add `DJANGO_API_URL` environment variable
- [ ] Add `SITE_API_KEY` environment variable (must match Django)
- [ ] Add `NODE_ENV=production`
- [ ] Deploy and test API connectivity

---

## Troubleshooting Quick Reference

| Symptom | Likely Cause | Fix |
|---|---|---|
| `No matching distribution found for cloudinary-storage` | Wrong package name in requirements.txt | Change to `django-cloudinary-storage` |
| `STATICFILES_STORAGE/STORAGES are mutually exclusive` | Both old and new storage settings defined | Remove `STATICFILES_STORAGE`, use only `STORAGES` |
| Django connects to SQLite instead of Supabase | Missing or incorrect `.env` file | Create `.env` with correct `DATABASE_URL` |
| Can't run migrations on Render | Free plan has no shell access | Run migrations locally against Supabase |
| 400 Bad Request error | Hostname not in `ALLOWED_HOSTS` | Add your domain to `ALLOWED_HOSTS` |
| CORS / CSRF errors | Frontend origin not trusted | Add frontend URL to `CSRF_TRUSTED_ORIGINS` |
| Frontend can't authenticate with backend | `SITE_API_KEY` mismatch | Ensure both services use the same key |
| Changes not appearing after push | Uncommitted local changes | `git add`, `git commit`, `git push` |
| Admin text invisible on dark background | White text on dark gradient | Change text color to `#FFD700` (gold yellow) |
| "could not connect to server" | Wrong Supabase credentials or IP blocked | Verify connection string and IP restrictions |

---

## Key Files Modified

| File | Changes |
|---|---|
| `requirements.txt` | Created with all dependencies; fixed `django-cloudinary-storage` package name |
| `.env.example` | Updated with Supabase config, detailed comments, and section headers |
| `.env` | Created with real credentials for local development |
| `afronative/settings.py` | Removed `STATICFILES_STORAGE`, added `WhiteNoiseMiddleware`, updated `STORAGES` block |
| `static/admin/custom-admin.css` | Changed all dashboard text from white to gold yellow (`#FFD700`) |
| `.gitignore` | Ensured `.env` and `db.sqlite3` are excluded |

---

## Lessons Learned Summary

1. **Always verify PyPI package names** — `cloudinary-storage` does not exist; the correct name is `django-cloudinary-storage`.
2. **Django 4.2+ uses `STORAGES`** — The old `STATICFILES_STORAGE` setting conflicts with the new `STORAGES` dictionary.
3. **`.env` is not `.env.example`** — You must create an actual `.env` file with real values; the example is just a template.
4. **Free Render has no shell** — Run migrations locally against your cloud database instead.
5. **Git is the source of truth** — Uncommitted changes never reach production; always commit and push.
6. **Shared secrets must match** — `SITE_API_KEY` must be identical across Django and Express.
7. **Contrast matters** — White text on dark backgrounds is hard to read; use bright colors with text shadows.
8. **Each environment has its own variables** — Local `.env` and Render environment variables are independent.

---

*Document created: 23 November 2026*
*Project: AfroNative Admin Sites*
*Stack: Django + Express + Supabase + Cloudinary + Render + Vercel*
