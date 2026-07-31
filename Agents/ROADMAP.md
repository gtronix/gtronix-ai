# ROADMAP.md — Phases and exit criteria

Work proceeds **one phase at a time**. Do not start the next phase until the current phase’s exit criteria are met. Detail the active phase in `TASKS.md`.

Status legend: `not started` · `in progress` · `done` · `blocked`

---

## Phase 0 — Bootstrap

**Goal:** Repo and agent docs are ready; local environment can run.

**Status:** `in progress`

### Work

- Customize `Agents/SPEC.md` for the product.
- Confirm Dockerfiles use Astral uv images (`python3.14-trixie` / `python3.14-trixie-slim` preferred).
- Confirm **dev** and **prod** Compose files under `docker/`.
- Confirm frontend stack: Tailwind, Heroicons, Crispy.
- Confirm test runners and CI skeleton exist (or are planned in Phase 1).

### Exit criteria

- [ ] SPEC names the product and lists in-scope features (including Tailwind / Heroicons / Crispy).
- [ ] `docker compose -f docker/docker-compose.dev.yml up -d --build` brings up the app DB stack on an Astral uv base image.
- [ ] `docker/docker-compose.prod.yml` exists and documents the slim runtime image.
- [ ] Agent can follow `AGENTS.md` without missing critical paths.

---

## Phase 1 — Foundation

**Goal:** Django project skeleton, DB connectivity, auth baseline, and progress tracking.

**Status:** `not started`

### Work

- Project layout (`config/`, `apps/`, templates, static).
- Wire Tailwind build, Heroicons, and Crispy (Tailwind pack) into settings/templates.
- PostgreSQL settings, initial migrations, admin entry point.
- Authentication flows required by SPEC.
- Seed `TASKS.md` for Phase 2 once foundation is green.

### Exit criteria

- [ ] App serves a health/home page locally via Docker (Astral uv image).
- [ ] Base template loads Tailwind CSS; sample form uses Crispy; at least one Heroicon appears in chrome/nav.
- [ ] Migrations apply cleanly on a fresh DB.
- [ ] Auth flows required by SPEC have tests (at least unit; E2E if UI).
- [ ] CI can run unit tests on the skeleton (even if E2E comes next).

---

## Phase 2 — Core product features

**Goal:** Implement domain features from SPEC, highest value first.

**Status:** `not started`

### Work

- One vertical slice at a time (model → view/API → UI → tests).
- Keep `TASKS.md` as the only active checklist for this phase.
- Regression-check prior slices before each new task.

### Exit criteria

- [ ] Every Phase-2 item in SPEC marked done or explicitly deferred in SPEC.
- [ ] Unit + E2E coverage for primary user journeys.
- [ ] No known P0/P1 bugs in completed flows.

---

## Phase 3 — Hardening

**Goal:** Performance, security, accessibility, and ops readiness.

**Status:** `not started`

### Work

- Query/caching pass; security review against SPEC.
- A11y pass on primary flows; logging and health checks.
- Coverage and flake triage; docs for run/deploy.

### Exit criteria

- [ ] Coverage / quality gates in SPEC met or waived in writing.
- [ ] Security checklist in SPEC satisfied.
- [ ] Prod Compose build succeeds; health checks pass.

---

## Phase 4 — Release

**Goal:** Ship via CI/CD with confidence.

**Status:** `not started`

### Work

- Jenkins (or CI) pipeline green on main.
- Staging/prod deploy dry-run.
- Release notes / README usage accurate.

### Exit criteria

- [ ] Pipeline green: unit, lint, E2E, prod image.
- [ ] Deploy path documented and exercised once.
- [ ] SPEC success criteria all checked.

---

## How to advance a phase

1. Confirm every exit criterion checkbox for the current phase.
2. Set that phase’s status to `done`.
3. Set the next phase to `in progress`.
4. Replace `TASKS.md` contents with that phase’s small jobs (keep a short “carried over” section if needed).
