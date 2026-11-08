# Revival plan

Audit date: 2026-11-08
Target: current stable Django, modern Python packaging (uv), no Heroku/Fly.io dependency.

The audit was run against **Django 6.1.3** (latest stable) and **Django 5.2.19** (LTS) in a
throwaway environment. The repository itself was not modified for the audit.

Results that went well:

- `manage.py check` passes on Django 6.1.
- `makemigrations --check` reports no schema drift.
- Every dependency except one has a current release compatible with modern Django.

Everything below is a TODO for a human. Items are ordered by severity.

---

## P0 — Decide this before touching anything else

- **`django-hashid-field` is the blocker for Django 6.x.**
  - It works on Django 5.2.19. On 6.1.3, every lookup and update by card ID fails with
    `AttributeError: 'tuple' object has no attribute 'extend'`.
  - That breaks the claim flow, sending a card, admin edit pages, and DRF detail routes.
    The app is unusable on 6.1 as-is.
  - Last release was May 2024, and its classifiers stop at Django 5.0. Assume it will not
    be fixed soon.
  - Two sane paths:
    - **Fastest:** upgrade to Django 5.2 LTS now, with Python 3.13/3.14 and all other
      libraries. Postpone 6.x until the ID solution is replaced. 5.2 is supported until
      April 2028; confirm on the [Django download page](https://www.djangoproject.com/download/).
    - **Target:** replace `HashidAutoField` with your own `code` field (unique, short,
      generated on save) plus a normal `BigAutoField` primary key, then move to 6.1.
  - Either way, **existing printed codes on physical postcards must keep working**.
    Backfill the new `code` from the current hashid values before switching; do not
    regenerate codes.
- **Check the remaining libraries on 6.1.**
  - `django-storages 1.14.6` only claims Django 5.1 support. Imports pass, but test a real
    S3 upload.
  - `django-timezone-field 7.2.2` pins `Django < 6.2`, so it will block the next upgrade.
  - DRF 3.18.3, django-countries 9.1.0, and django-environ 0.14.0 are fine with 6.1.
- **Pick a Python version.**
  - Django 6.1 needs 3.12+.
  - 3.14.9 is installed on the development machine and works in the audit.
  - 3.13 is the conservative choice if `django-hashid-field` stays for a while.

---

## P1 — Silent breakage and real bugs

- **`DEFAULT_FILE_STORAGE` and `STATICFILES_STORAGE` are dead settings.**
  - Removed in Django 5.1. On 6.1 they are silently ignored: `STORAGES` still points at
    local filesystem storage.
  - In production that means uploaded postcard images land on the container's ephemeral
    disk, and static files are not uploaded to S3.
  - Move both to the `STORAGES` setting (`default` and `staticfiles` aliases), set
    `MEDIA_URL`, and keep the two storage classes as backends.
  - This is the single most dangerous upgrade item.
  - Reference: [Django `STORAGES` setting](https://docs.djangoproject.com/en/6.1/ref/settings/#storages)
- **Remove `USE_L10N`.** Removed in Django 5.0; currently it is just an ignored attribute.
- **Replace `datetime.utcnow()`.** Three places (`api.py`, two claim views).
  - It produces naive datetimes (verified `RuntimeWarning` on save) and is deprecated in
    Python 3.12+.
  - Use the timezone-aware helper from `django.utils.timezone`.
- **Claiming is not atomic.**
  - Both claim views do "read, then write", so two requests can claim the same card.
  - Do one conditional update where `received_at` is still null, or lock the row.
  - Also merge `form.save()` and the `received_at` write into one operation.
- **`claim_comment` length mismatch.**
  - Model says 100, both forms allow 160.
  - Comments of 101–160 characters pass validation and then raise a DB error on PostgreSQL.
  - Pick one length; widen the model with a migration if needed.
- **`/list/` crashes for anonymous users** (verified:
  `AttributeError: 'AnonymousUser' has no attribute 'timezone'`).
  - `ListView.setup()` runs before the `staff_member_required` decorator, so the login
    redirect never happens.
  - Use a defensive lookup with a fallback timezone.
- **`CardFaceView.parser_class` is a typo.**
  - DRF reads `parser_classes`.
  - Coincidentally, the intended `FileUploadParser` would reject the multipart `FormData`
    the JavaScript sends, so just use the default parsers.
- **`ALLOWED_HOSTS = [None]` when `EXTERNAL_DOMAIN` is unset.**
  - Every request returns 400.
  - Filter out empty values.
  - CI also still sets `HEROKU_DOMAIN`, so it tests with this broken value.
- **Environment handling.**
  - `SECRET_KEY`, `HASHID_FIELD_SALT`, `ADMIN_URL`, and `DATABASE_URL` are hard
    requirements even for `manage.py help`.
  - There are no local defaults and no `.env` reading (`django-environ` needs an explicit
    `read_env()` call).
  - `docker-compose.yml` sets `DJANGO_SECRET_KEY`, which the app never reads.
  - Add a `.env.example`, read `.env` locally, and either supply dev defaults or split
    settings into base/dev/prod.
- **`STATIC_ROOT` is not set.**
  - `collectstatic` fails outright (verified).
  - It is needed for local development, CI, and image builds.
- **S3 details.**
  - `STATIC_URL` is built from a possibly-empty bucket name, so local dev gets
    `https://None.s3.amazonaws.com/...` and broken flags.
  - `public-read` ACLs do not work on newer S3 buckets with Object Ownership enforced.
    Use a bucket policy or CloudFront instead of `default_acl`.
  - Media URLs are signed and expire after one hour; templates link them directly.
    Decide whether that is acceptable, raise the expiry, or use CloudFront.
  - Prefer instance roles / OIDC over long-lived `AWS_ACCESS_KEY_ID` values.
  - Reference: [django-storages S3 backend](https://django-storages.readthedocs.io/en/latest/backends/amazon-S3.html)

---

## P2 — Security and production hardening

- **`manage.py check --deploy` reports five warnings:**
  - no HSTS,
  - no SSL redirect,
  - no secure session cookie,
  - no secure CSRF cookie,
  - weak test key.
  - Set the `SECURE_*` and `*_COOKIE_SECURE` settings for production.
  - Reference: [deployment checklist](https://docs.djangoproject.com/en/6.1/howto/deployment/checklist/)
- **Proxy awareness.**
  - Behind Fly, Render, or any reverse proxy you need `SECURE_PROXY_SSL_HEADER` and
    `CSRF_TRUSTED_ORIGINS` (with scheme).
  - Without them, HTTPS detection and CSRF origin checks misbehave.
- **The public claim endpoint is brute-forceable.**
  - Codes are 5 characters over a 36-character alphabet, derived from sequential IDs, with
    no throttling.
  - Add rate limiting (DRF throttles or `django-ratelimit`) and/or longer codes.
- **API auth model.**
  - `BasicAuthentication` should only be used over TLS.
  - The API currently lets any authenticated user read, edit, and delete all cards.
    Confirm that is intentional, or add ownership/permissions.
- **Upload limits.**
  - Set `DATA_UPLOAD_MAX_MEMORY_SIZE` and `FILE_UPLOAD_MAX_MEMORY_SIZE` for photos.
  - Validate image content and set Pillow's `MAX_IMAGE_PIXELS` to guard against
    decompression bombs.
- **Sentry.**
  - `traces_sample_rate=1.0` traces every request and is initialized at settings import.
  - Drive it from env, set `environment` and `release`, and disable PII.
- **Admin exposure.**
  - `ADMIN_URL` is the only protection. Consider an IP allowlist or 2FA for admin.
- **Hygiene.**
  - Remove the empty `.ai-jail` file.
  - Stop serving the 48.5 mm LibreOffice label template from `static/`.

---

## P3 — Python project structure (uv)

- **Replace `requirements*.txt`, `runtime.txt`, and `setup.cfg` with a proper
  `pyproject.toml`:**
  - `[project]` metadata, `requires-python`, runtime dependencies.
  - `[dependency-groups]` for dev/test tools.
  - `uv.lock` committed, `.python-version` for the interpreter.
  - `uv sync` / `uv run manage.py ...` in the README and CI.
  - Reference: [uv documentation](https://docs.astral.sh/uv/)
- **Dependency cleanup:**
  - `psycopg2-binary` → `psycopg[binary]`. Django 4.2+ supports psycopg 3, and
    psycopg2-binary is explicitly discouraged for production.
  - `pytz` is unused since Django 4.0 (zoneinfo).
  - `markdown` is not imported anywhere; DRF no longer needs it.
  - `tzdata` only matters on Windows.
  - Keep `boto3` but let `django-storages[s3]` pull it, or keep it explicit with a comment.
- **Tooling.**
  - Ruff for lint and format, replacing flake8 and black.
  - The current flake8 ignores (`E41`, `E702`, `E731`) hide real problems.
  - Pick one line length; the repo currently mixes 79 and 80.
- **Settings layout.**
  - A single env-driven settings file is acceptable.
  - If you want the standard layout, use a `settings/` package with base/dev/prod.
  - Also add `DEFAULT_AUTO_FIELD`.
- **Tests.**
  - There is one meaningless smoke test.
  - Add coverage for claim (success, double claim, invalid code, comment length), send
    (409 and 400 paths), face upload, pregenerate, and timezone display.
  - Decide between pytest-django and the Django runner; right now pytest is installed but
    CI runs `manage.py test`.
- **CI checks.**
  - Add `makemigrations --check` and `check --deploy` alongside tests.

---

## P4 — Removing Heroku / Fly.io

- **Delete the platform files:**
  - `Procfile`
  - `runtime.txt`
  - `fly.toml`
  - `release.sh`
  - the "Fly.io Deploy" workflow
- **Rewrite the README.** It still describes Heroku-18 and free dynos.
- **Fix the Dockerfile.**
  - `python:3.10-alpine` with `libressl-dev` and `postgresql-dev` is stale and likely will
    not build on a current Alpine.
  - Move to `python:3.13-slim` (or the official uv image), install with
    `uv sync --frozen --no-dev`, run as a non-root user, and add a healthcheck.
  - Run `collectstatic` during the build or as an explicit release step.
- **Fix `docker-compose.yml`.**
  - Drop the obsolete `version:` key.
  - Move from Postgres 11 to 17.
  - Use the env names the app actually reads.
  - Add a healthcheck.
  - Stop mounting only `jiaoge/`; templates and other apps drift from the image.
- **Make deployment generic.**
  - Document a release step (`migrate`, `collectstatic`) that any platform can run.
  - Add a small `/healthz` endpoint for platform health checks.
- **README contents:**
  - env var table,
  - uv quickstart,
  - Docker deployment,
  - S3 bucket-policy setup,
  - how claim URLs are generated.

---

## P5 — Code and UI quality

- **N+1 queries.**
  - `CardAdmin` and the card list template walk `card.to` and country fields.
  - Add `list_select_related` / `select_related("to")`.
- **Small model issues.**
  - `Card.__str__` uses the fragile `a and b or c` idiom.
  - `face_upload_path` uses `date.today()` instead of `timezone.localdate()`.
  - `Contact.language` and `SUPPORTED_LANGUAGES` are never used in any UI.
- **DRF.**
  - Both viewsets have unordered querysets (pagination warnings).
  - No pagination.
- **Templates.**
  - `card_detail.html` and `code_claim.html` have unclosed `<fieldset>` tags.
  - Some strings are hardcoded English while others use `{% trans %}`; add `LANGUAGES`.
  - The JavaScript hardcodes `/api/...`; use `{% url %}` so a path prefix does not break it.
  - jQuery 3.4.1 plus a vendored multi-select plugin are old; this can be plain JavaScript.
  - Emoji-only click targets are not keyboard-accessible and have no labels.
- **`landing`.**
  - It is staff-only but redirects anonymous users to `/code-claim`, which is confusing.
  - Make it public or send users to the admin login.
- **i18n.**
  - German has 13 translated strings; Polish has 12 plus one fuzzy entry.
  - Fine for now, but revisit after the template work.

---

## Suggested order of work

1. Decide 5.2 LTS vs. replacing hashid (P0); nothing else matters until this is settled.
2. Convert packaging to uv and pin the interpreter (P3); this makes every later step
   reproducible.
3. Move to `STORAGES`, fix env/`ALLOWED_HOSTS`/`STATIC_ROOT`, delete dead settings (P1).
4. Fix timezone handling and make claiming atomic (P1).
5. Add real tests and modern CI (P3/P4).
6. Docker and README platform cleanup (P4).
7. Security settings, claim throttling, upload limits (P2).
8. Templates, N+1, small model cleanups (P5).

---

## Not verified during the audit

- Real S3 uploads and downloads.
- Admin flows in a browser.
- Behaviour against a real PostgreSQL instance.
- The redirect/claim flow end to end on Django 6.1 (it cannot work until the hashid
  blocker is resolved).

The compatibility result comes from SQLite plus `manage.py check`. Verify the storage and
claim paths against PostgreSQL and S3 before trusting them.
