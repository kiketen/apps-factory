# Apps Factory

A repeatable, AI-driven pipeline for taking app ideas from a one-line thought to a published Android app.

```
Idea ──► 0. Triage ──► 1. Define ──► 2. Design ──► 2.5 Setup ──► 3. Implement ──► 4. Ship
          pitch.md      spec.md       screens/       stack.md      app repo         Play Store
                                      tokens.md      services      (slices + tests)
```

Every phase **produces a written artifact that the next phase consumes**. AI does the work inside each phase; a human approves at the gate at the end of each phase.

## Principles

1. **Specific inputs, autonomous execution.** AI works hands-off only when the input is concrete. The spec and screen specs are what make that possible.
2. **Human gates, not human labor.** You decide: which idea, what's out of scope, whether a screen feels right. Everything between those decisions is delegated.
3. **Tests define "done".** Acceptance criteria become tests before code. "Done" = tests pass, not "the agent says so".
4. **Reuse everything.** Templates, conventions and prompts live here, so each new app is cheaper than the last.

## Repository layout

| Path | What it is |
|---|---|
| `process/` | One file per phase: inputs, outputs, steps, prompts, gate checklist |
| `skills/` (planned) | Reusable skills for the non-code work: service setup, store listing, publishing, reviews, ASO. Packaged as a Claude Code plugin installed in each app repo |
| `templates/` | Blank artifacts copied for each new app (pitch, spec, screen spec, tokens, app CLAUDE.md, slice) |
| `ideas/backlog.md` | Every idea, one line each, with status |
| `apps/<app-slug>/` | Working folder for one app during phases 0–2 (pitch, spec, screens) |
| `CLAUDE.md` | Instructions for the AI agent operating the factory |

When an app passes the Phase 2.5 gate, it gets its **own repository** seeded with its `apps/<app-slug>/` docs and `templates/app-CLAUDE.md`. The folder here stays as the record of how it was defined.

## Starting a new app

```bash
cp -r templates apps/<app-slug>   # then delete what you don't need yet
```

Then tell the agent: *"Run Phase 0 for `<app-slug>`"* and follow `process/`.

## Status

Version 0.1, a first draft of the process, to be polished with each app that goes through it.
