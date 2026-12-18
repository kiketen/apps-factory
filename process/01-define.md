# Phase 1: Define

**Goal:** a spec precise enough that design and implementation can run with minimal questions.

- **Input:** approved `pitch.md`
- **Output:** `apps/<app-slug>/spec.md`

## Steps

1. **Interview.** The agent asks one question at a time until it can fill every section of `templates/spec.md`. It pushes back on scope.
2. **Core loop first.** Agree on the single action users repeat, before any feature list.
3. **MVP scope.** Explicit *In* and *Out* lists. The Out list is as important as the In list.
4. **User stories** with testable acceptance criteria (Given / When / Then). These become tests in Phase 3.
5. **Data model draft** and **monetization**.
6. **Success metric:** the one number that says the app works.
7. **Review pass:** the agent rereads the spec as a skeptical engineer and lists ambiguities; resolve them.

## Prompt

> Run Phase 1 for `<app-slug>`. Read `pitch.md`. Interview me one question at a time until you can write a complete `spec.md` from the template. Push back on anything that isn't essential for the MVP. When done, review it as a skeptical engineer and list every ambiguity.

## Gate ✅

- [ ] Every user story has acceptance criteria that could be a test
- [ ] Out-of-scope list exists and is non-trivial
- [ ] Data model covers every story
- [ ] No open ambiguities
- [ ] Human approves the spec
