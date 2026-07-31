# TASKS.md — Current phase jobs

**Current phase:** Phase 0 — Bootstrap (see `ROADMAP.md`)

Agents: pick the top unchecked task, finish it, verify, then mark it done. Keep this file short—only the **active** phase. Archive completed phases by moving them under “Done log” or deleting old checklists after the human agrees.

Status: `[ ]` open · `[x]` done · `[~]` blocked (add note)

---

## Now

- [ ] Customize `Agents/SPEC.md` (product name, users, domain features, out of scope).
- [ ] Skim `Agents/AGENTS.md` and confirm the session loop matches how you want agents to work.
- [ ] Confirm Dockerfiles `FROM` Astral images: prefer `ghcr.io/astral-sh/uv:python3.14-trixie` (dev/build) and `…:python3.14-trixie-slim` (prod runtime); note any fallback in TASKS.
- [ ] Confirm both Compose files exist and work: `docker/docker-compose.dev.yml` and `docker/docker-compose.prod.yml`.
- [ ] Verify local stack: copy `env.example` → `.env`, `docker compose -f docker/docker-compose.dev.yml up -d --build`, hit the app URL.
- [ ] Confirm frontend deps/plan: Tailwind CSS, Heroicons, django-crispy-forms (+ Tailwind pack) per SPEC/SKILLS.
- [ ] Confirm `uv` + test entrypoints (`scripts/run_tests.sh` or documented commands) work.
- [ ] When Phase 0 exit criteria are met, mark Phase 0 done in `ROADMAP.md` and replace this section with Phase 1 tasks.

## Blocked

_(Move blocked items here with a one-line reason and owner.)_

## Done log (optional)

- _(date)_ — _(task summary)_

---

## Task template (copy for new items)

```markdown
- [ ] **ID:** T-0xx — Short title
  - **Why:** Link to SPEC section or user outcome
  - **Do:** Concrete steps
  - **Verify:** Commands or E2E scenario
  - **Notes:**
```

## Rules

- One agent owner per task at a time.
- Prefer tasks that fit a single session.
- If a task grows large, split it before starting.
- Do not mark done without the **Verify** step succeeding.
