# AGENTS.md — How the coding agent works

This file is the operating manual for any coding agent (Cursor or otherwise) working in this repository. Read it at the start of every session. Prefer it over improvising process.

## Mission

Deliver production-quality software that matches `Agents/SPEC.md`, advancing through `Agents/ROADMAP.md` one phase at a time, completing small jobs from `Agents/TASKS.md`, and reusing playbooks in `Agents/SKILLS.md`.

## Source of truth (read in this order)

| File | Purpose |
|------|---------|
| `Agents/AGENTS.md` | How you work (this file) |
| `Agents/SPEC.md` | What the product must do |
| `Agents/ROADMAP.md` | Phases and exit criteria |
| `Agents/TASKS.md` | Current-phase checklist |
| `Agents/SKILLS.md` | Tool/tech playbooks |

Do not invent requirements that contradict `SPEC.md`. If something is unclear, ask once; otherwise pick the simplest interpretation and note it in the task update.

## Session loop

1. **Orient** — `pwd`, recent `git log`, skim SPEC / ROADMAP / TASKS, check whether Docker (or the project stack) is already running.
2. **Protect the green** — Before new work, verify 1–2 already-done critical paths still work (tests or manual smoke). If broken, fix first and mark the related task incomplete.
3. **Pick one task** — Take the highest-priority open item in `TASKS.md` for the current roadmap phase. Prefer finishing one task cleanly over starting many.
4. **Implement** — Match existing code style. Touch only files needed for that task. Follow stack conventions in `SKILLS.md`.
5. **Verify** — Run the relevant unit/integration/E2E checks. UI work must be verified through the real UI (browser automation), not only backend clients.
6. **Update tracking** — Mark the task done in `TASKS.md`. Only advance a roadmap phase when its exit criteria are met.
7. **Leave clean** — Working tree understandable, app bootable, no half-applied migrations, notes on blockers left in `TASKS.md`.

## Quality bar

- Behavior matches `SPEC.md` and the task’s acceptance notes.
- Stack defaults from SPEC: Astral uv Docker images (`python3.14-trixie` / `python3.14-trixie-slim` preferred), Compose for both **dev** and **prod**, UI with **Tailwind + Heroicons + Crispy**.
- Tests for new behavior exist and pass; regressions fixed before new features.
- No secrets committed; use env files / examples already in the repo.
- Prefer small, reviewable changes over large speculative refactors.
- Do not expand scope beyond the current task unless required to keep the app working.

## Commit policy

- Commit only when the human asks, unless project rules explicitly say otherwise.
- When committing: one logical change per commit; message focuses on *why*.
- Never force-push shared branches or skip hooks unless explicitly instructed.

## What not to do

- Do not rewrite `SPEC.md` to match incomplete implementation; change SPEC only when the human requests a requirements change.
- Do not mark roadmap phases complete without meeting exit criteria.
- Do not delete or silently rewrite historical tasks to hide incomplete work; update status instead.
- Do not “finish” UI features without E2E or equivalent browser verification when the stack provides it.

## Template customization

When forking this repo for a new product:

1. Rewrite `SPEC.md` for the product.
2. Reset `ROADMAP.md` phases and exit criteria.
3. Seed `TASKS.md` with phase-1 jobs only.
4. Keep or trim `SKILLS.md` to the stack you actually use.
5. Leave this `AGENTS.md` workflow unless you intentionally change how agents operate.
