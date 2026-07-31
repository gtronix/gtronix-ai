# SPEC.md — What this project must do

Replace the placeholder sections below with your product. Until then, this template targets a **production-ready Django web app** (PostgreSQL, Docker, Jenkins, Playwright). Agents treat this file as requirements, not suggestions.

## Product

| Field | Value |
|-------|-------|
| Name | _(your product name)_ |
| One-liner | Production-ready Django web application with PostgreSQL, Docker, and CI/CD |
| Primary users | _(who uses it)_ |
| Out of scope | _(explicit non-goals)_ |

## Problem & outcome

**Problem:** _(what pain this solves)_

**Successful outcome:** Users can complete core workflows reliably; the app deploys via Docker; automated tests and CI pass; quality matches the criteria below.

## Technology stack

| Layer | Choice |
|-------|--------|
| Backend | Django 5.0+ |
| Database | PostgreSQL 15+ |
| Cache / queue | Redis / Celery _(optional — keep if needed)_ |
| API | Django REST Framework _(if API is in scope)_ |
| Frontend | Django templates + **Tailwind CSS** + **Heroicons** + **django-crispy-forms** (Crispy; Tailwind pack) |
| Package manager | `uv` (Astral) |
| Unit / integration tests | Django TestCase / pytest-django |
| E2E | Playwright (Python) |
| Containers | Docker images from Astral uv (`ghcr.io/astral-sh/uv:…`); Compose for **dev** and **prod** |
| CI/CD | Jenkins |

### Docker base images (required)

Use official Astral uv images — see [Available images](https://docs.astral.sh/uv/guides/integration/docker/#available-images).

| Role | Preferred tag | Notes |
|------|---------------|--------|
| Dev / build | `ghcr.io/astral-sh/uv:python3.14-trixie` | Full Trixie + Python 3.14 + uv (compilers, Playwright deps, Tailwind CLI installs) |
| Prod runtime | `ghcr.io/astral-sh/uv:python3.14-trixie-slim` | Slim Trixie + Python 3.14 + uv |

**Flexibility:** If a preferred tag is unavailable, a dependency needs a different Python, or the human overrides, fall back within the same family — e.g. `python3.13-trixie` / `python3.13-trixie-slim`, or other `python3.x-trixie(-slim)` tags from the Astral catalog. Prefer Trixie over Alpine unless there is a clear reason. Pin a uv version tag when reproducibility matters (`ghcr.io/astral-sh/uv:0.x.y-python3.14-trixie-slim`).

Do **not** invent alternate bases (plain `python:…` + curl-install uv) unless SPEC is updated; privilege Astral-derived images.

### Docker Compose (required)

| File | Purpose |
|------|---------|
| `docker/docker-compose.dev.yml` | Local development: hot reload, bind-mount source, keep container `.venv` (anonymous/named volume per [uv Docker guidance](https://docs.astral.sh/uv/guides/integration/docker/)), Postgres (+ Redis if needed), optional Playwright service |
| `docker/docker-compose.prod.yml` | Production-oriented: slim runtime image, gunicorn (or equivalent), Postgres, Nginx for static/reverse proxy, health checks, non-root where applicable |

### Frontend stack (required)

- **Tailwind CSS** for styling (standalone CLI or documented build path; no Bootstrap as default).
- **Heroicons** for icons in templates (SVG / package consistent with the project).
- **django-crispy-forms** (+ Tailwind crispy template pack) for form rendering — do not hand-roll form HTML when Crispy covers it.

## Architecture constraints

- `manage.py` at repo root; `config/` for settings; `apps/` for Django apps.
- Separate settings for development and production.
- Secrets via environment variables (see `env.example`); never commit real secrets.
- Migrations are the only supported schema change path.
- App images `FROM` Astral uv tags above; **dev** and **prod** each have a Compose file under `docker/`.
- Templates use Tailwind utility classes, Heroicons, and Crispy forms.
## Functional requirements

### Authentication & accounts

- [ ] Register (email verification if required by product)
- [ ] Login / logout
- [ ] Password reset
- [ ] Profile management
- [ ] Session handling

### Domain features

_(List product-specific features as checkboxes. Agents implement only what is listed here or in the current roadmap phase.)_

- [ ] _(feature 1)_
- [ ] _(feature 2)_

### Admin

- [ ] Django admin configured for core models
- [ ] Useful filters, search, and permissions

### API _(if in scope)_

- [ ] REST endpoints for agreed resources
- [ ] Auth (token or JWT)
- [ ] OpenAPI/Swagger docs
- [ ] Rate limiting

### Frontend & UX

- [ ] Responsive, mobile-first UI built with Tailwind
- [ ] Icons via Heroicons on primary screens
- [ ] Forms rendered with Crispy (Tailwind pack)
- [ ] Client + server validation
- [ ] Clear loading and error states
- [ ] Accessibility target: WCAG 2.1 AA for primary flows

## Non-functional requirements

| Area | Requirement |
|------|-------------|
| Security | CSRF, XSS, SQLi defenses; hashed passwords; env-based secrets |
| Performance | Primary pages < 2s under normal load; queries optimized; caching where specified |
| Reliability | Graceful errors; health check endpoint |
| Test coverage | Meaningful coverage > 80% on app code; all critical paths have E2E |
| Ops | Logging; migrations on deploy; static collection; Docker health checks |

## Testing requirements

- Unit tests for models, views, forms, utilities.
- Integration tests for multi-component flows and APIs.
- E2E tests for primary user journeys (auth, CRUD, errors) with screenshots where useful.
- Cross-browser E2E as configured (Chrome / Firefox / WebKit).

## Deployment requirements

- Dev: `docker/docker-compose.dev.yml` — Astral `python3.14-trixie` (or agreed fallback), hot reload, volume-mounted code.
- Prod: `docker/docker-compose.prod.yml` — build on `python3.14-trixie`, runtime `python3.14-trixie-slim` (or agreed fallback); non-root; Nginx for static/reverse proxy; SSL-ready; health checks.
- CI: checkout → build → migrate/tests → lint/coverage → E2E → prod image on main when green.

## Success criteria (definition of done for the product)

1. All in-scope functional requirements above are implemented and verified.
2. No open critical bugs; error handling is user-safe.
3. Code follows Django / PEP 8 conventions used in this repo.
4. Unit, integration, and E2E suites pass in CI.
5. Production Compose stack boots; health checks pass.

## Change control

Requirements changes go through the human: update this SPEC, adjust `ROADMAP.md` / `TASKS.md`, then implement. Agents do not silently drop or invent major features.
