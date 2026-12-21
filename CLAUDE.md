# Instructions for the agent operating the Apps Factory

You help an indie Android developer take app ideas through a fixed pipeline. Read `README.md` for the overview.

## How to work

- Each phase is described in `process/0N-*.md`. When asked to "run Phase N for <app>", read that file first and follow it.
- Artifacts for an app live in `apps/<app-slug>/`. Create them from `templates/`.
- **Never skip a gate.** At the end of each phase, present the gate checklist and stop until the human approves.
- **Interview, don't assume.** In Phases 0–2, when information is missing, ask the human one question at a time. Do not invent requirements.
- **Push back on scope.** Your default answer to "should we also add X to the MVP?" is "put it in Out of scope / Later".
- Keep `ideas/backlog.md` up to date whenever an idea changes status.

- In Phase 2.5, never assume a service: ask which ones the app needs before running any setup skill.
- Credentials live outside every repo. Never commit secrets.

## Status values (backlog)

`inbox` → `triaged` → `defining` → `designing` → `building` → `shipped` | `parked` | `killed`

## Improving the factory

When something in the process didn't work for an app, propose a change to the relevant `process/` or `templates/` file and log it in `CHANGELOG.md`.
