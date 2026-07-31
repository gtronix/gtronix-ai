# SKILLS.md — Reusable tool & technology playbooks

Capture durable how-tos here so agents do not rediscover the same commands each session. Keep entries short; link to deeper docs under `docs/` when needed.

When you learn a non-obvious fix or command sequence, **add or update a skill** in the same PR/change.

---

## Index

| Skill | When to use |
|-------|-------------|
| [Agent docs](#skill-agent-docs) | Orienting, updating SPEC/ROADMAP/TASKS |
| [uv](#skill-uv) | Install deps, run Python tools |
| [Django](#skill-django) | Models, migrations, tests, admin |
| [Frontend: Tailwind, Heroicons, Crispy](#skill-frontend-tailwind-heroicons-crispy) | Templates, forms, icons, CSS build |
| [Docker / Astral uv images](#skill-docker--astral-uv-images) | Dockerfiles + Compose (dev/prod) |
| [Playwright E2E](#skill-playwright-e2e) | Browser verification |
| [Jenkins CI](#skill-jenkins-ci) | Pipeline expectations |
| [Quality gates](#skill-quality-gates) | Lint, types, coverage |

---

## Skill: Agent docs

**Read order:** `AGENTS.md` → `SPEC.md` → `ROADMAP.md` → `TASKS.md` → this file.

**Update rules:**

- SPEC = requirements only (human-approved changes).
- ROADMAP = phase status + exit criteria checkboxes.
- TASKS = active phase checklist only.
- After finishing a task, update TASKS in the same session.

---

## Skill: uv

This repo prefers **uv** over plain pip.

```bash
# Install uv if missing
curl -LsSf https://astral.sh/uv/install.sh | sh

# Sync / install
uv venv
source .venv/bin/activate
uv pip install -r requirements/development.txt

# Run tools
uv run python manage.py migrate
uv run pytest
uv run playwright install --with-deps chromium
```

Deeper guide: `docs/UV_USAGE.md`.

---

## Skill: Django

```bash
# Inside Compose Django service (typical)
docker compose -f docker/docker-compose.dev.yml exec django uv run python manage.py makemigrations
docker compose -f docker/docker-compose.dev.yml exec django uv run python manage.py migrate
docker compose -f docker/docker-compose.dev.yml exec django uv run python manage.py test
docker compose -f docker/docker-compose.dev.yml exec django uv run python manage.py createsuperuser
```

**Conventions:**

- Apps live under `apps/`; settings under `config/`.
- Always generate and review migrations after model changes.
- Prefer Django built-ins (auth, admin, forms) before custom frameworks.
- Forms: use **Crispy** + Tailwind pack; icons: **Heroicons**; styling: **Tailwind** (see Frontend skill).
- CSRF on all unsafe form posts; no secrets in settings modules.

---

## Skill: Frontend (Tailwind, Heroicons, Crispy)

**Required stack** (see `SPEC.md`): Tailwind CSS, Heroicons, django-crispy-forms with a Tailwind template pack.

**Typical setup:**

- Depend on `django-crispy-forms` and a Tailwind crispy pack (e.g. `crispy-tailwind`); set `CRISPY_ALLOWED_TEMPLATE_PACKS` / `CRISPY_TEMPLATE_PACK` to `tailwind`.
- Source CSS under `static/src/` (e.g. `input.css`); build to `static/css/styles.css` via Tailwind CLI in the image or a documented script.
- Prefer Heroicons SVGs (inline or a small include/partial) over ad-hoc icon fonts.
- Render forms with `{% load crispy_forms_tags %}` and `{{ form|crispy }}` (or `{% crispy form %}`) unless a layout object is needed.

**Gotchas:** Rebuild CSS after template class changes in prod builds; keep Bootstrap out of the default stack; do not duplicate form markup that Crispy already provides.

---

## Skill: Docker / Astral uv images

**Source of truth:** [uv Docker — available images](https://docs.astral.sh/uv/guides/integration/docker/#available-images).

**Preferred `FROM` lines:**

| Image | Tag |
|-------|-----|
| Dev / builder | `ghcr.io/astral-sh/uv:python3.14-trixie` |
| Prod runtime | `ghcr.io/astral-sh/uv:python3.14-trixie-slim` |

**Fallback order** (only if preferred tags fail or Python must change): same minor on Trixie (`python3.13-trixie` / `python3.13-trixie-slim` → older `python3.x-trixie(-slim)`). Avoid Alpine unless required. Document any override in `TASKS.md`.

**Compose files (both required):**

```bash
# Dev
docker compose -f docker/docker-compose.dev.yml up -d --build
docker compose -f docker/docker-compose.dev.yml ps
docker compose -f docker/docker-compose.dev.yml logs -f django
docker compose -f docker/docker-compose.dev.yml down

# Prod
docker compose -f docker/docker-compose.prod.yml build
docker compose -f docker/docker-compose.prod.yml up -d
docker compose -f docker/docker-compose.prod.yml down
```

**uv-in-Docker practices:**

- Prefer Astral derived images (uv preinstalled) over copying the distroless binary unless multi-stage needs it.
- Bind-mount source in dev; **exclude / preserve** `.venv` with a volume so the Linux venv is not overwritten by the host ([Developing in a container](https://docs.astral.sh/uv/guides/integration/docker/#developing-in-a-container)).
- Use cache mounts for `/root/.cache/uv`; `UV_LINK_MODE=copy`; prod may set `UV_COMPILE_BYTECODE=1` / `UV_NO_DEV=1`.
- Keep `.venv` out of the build context (`.dockerignore`).

Dockerfiles: `docker/Dockerfile.dev`, `docker/Dockerfile.prod`. Env: `env.example`. Setup: `scripts/setup.sh`.

---

## Skill: Playwright E2E

UI features are not done until exercised in a real browser.

```bash
docker compose -f docker/docker-compose.dev.yml run --rm playwright \
  uv run playwright test

docker compose -f docker/docker-compose.dev.yml run --rm playwright \
  uv run playwright test tests/e2e/example.spec.py
```

**Do:** `goto` / `click` / `fill`, screenshots, assert visible text/state, watch console errors.  
**Don’t:** mark UI done from Django test client alone; don’t bypass the UI with `evaluate` shortcuts.

Fixtures/helpers: `tests/e2e/`.

---

## Skill: Jenkins CI

Pipeline lives in `jenkins/Jenkinsfile` (Compose helper: `docker/docker-compose.jenkins.yml`).

Expect roughly: checkout → build images → unit tests → lint/coverage → E2E → prod image on main when green.

Local parity: `scripts/run_tests.sh` before pushing.

---

## Skill: Quality gates

```bash
# Examples — adjust to how the project invokes tools
uv run black --check .
uv run flake8
uv run mypy .    # if configured; see pyproject.toml
uv run coverage run -m pytest && uv run coverage report
```

Configs: `pyproject.toml`, `.flake8`, `pytest.ini`. Pre-commit: `.pre-commit-config.yaml`.

---

## Adding a new skill

1. Add a row to the Index table.
2. Add a `## Skill: Name` section with **when**, **commands**, and **gotchas**.
3. Keep it under ~40 lines; link out for long tutorials.
