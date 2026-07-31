# gtronix-ai

Agent-driven Django web app starter. Product requirements and delivery phases live under `Agents/`; the app itself is still in **Phase 0 — Bootstrap**.

## Stack (target)

| Layer | Choice |
|-------|--------|
| Backend | Django 5.0+ |
| Database | PostgreSQL 15+ |
| Frontend | Templates + Tailwind CSS + Heroicons + django-crispy-forms |
| Packages | [uv](https://docs.astral.sh/uv/) (Astral) |
| Containers | Astral uv images + Compose (`docker/…dev.yml`, `docker/…prod.yml`) |
| Tests | Django / pytest-django + Playwright E2E |
| CI/CD | Jenkins |

## Repo map

| Path | Purpose |
|------|---------|
| [`Agents/AGENTS.md`](Agents/AGENTS.md) | How coding agents work in this repo |
| [`Agents/SPEC.md`](Agents/SPEC.md) | Product requirements (source of truth) |
| [`Agents/ROADMAP.md`](Agents/ROADMAP.md) | Phases and exit criteria |
| [`Agents/TASKS.md`](Agents/TASKS.md) | Active-phase checklist |
| [`Agents/SKILLS.md`](Agents/SKILLS.md) | Stack playbooks (uv, Docker, Playwright, …) |

Read order for agents: **AGENTS → SPEC → ROADMAP → TASKS → SKILLS**.

## Current status

- **Phase:** 0 — Bootstrap (`in progress`)
- **Next:** Customize `Agents/SPEC.md` (product name, users, features), then stand up Docker / Compose and the Django skeleton per `TASKS.md`.

App layout (`config/`, `apps/`, `docker/`, etc.) will appear as Phase 0–1 complete.

## Local run (once Docker is in place)

```bash
cp env.example .env
docker compose -f docker/docker-compose.dev.yml up -d --build
```

Exact commands and image tags are documented in `Agents/SKILLS.md`.

## Contributing

1. Pick the top open task in `Agents/TASKS.md`.
2. Implement against `Agents/SPEC.md`; do not invent requirements.
3. Verify (tests / UI as required by the task).
4. Mark the task done in `TASKS.md`; advance roadmap phases only when exit criteria are met.

Commit only when asked. Prefer small, reviewable changes.
