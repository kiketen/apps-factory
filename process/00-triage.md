# Phase 0: Triage

**Goal:** decide which idea is worth building next, and kill the rest early and cheaply.

- **Input:** a one-line idea in `ideas/backlog.md`
- **Output:** `apps/<app-slug>/pitch.md` with a score and a go / park / kill decision

## Steps

1. Add the idea to `ideas/backlog.md` with status `inbox`.
2. Fill `templates/pitch.md` into `apps/<app-slug>/pitch.md` by interviewing the human.
3. **Market research (AI):**
   - Find the 5–10 closest competitors on Google Play.
   - Mine their 1–3★ reviews: what do users complain about or wish existed?
   - Note pricing and monetization models used.
4. **Score** each criterion in the pitch (1–5) and write a one-paragraph verdict.
5. Update the backlog status.

## Prompt

> Run Phase 0 for `<app-slug>`. Interview me one question at a time to fill in the pitch, then research competitors on Google Play, mine their negative reviews, and score the idea. Be honest: recommend killing it if it's weak.

## Gate ✅

- [ ] Pitch fully filled in, no placeholders
- [ ] At least 5 competitors analyzed, with complaints summarized
- [ ] Clear differentiator in one sentence
- [ ] Kill criteria written down
- [ ] Human decision recorded: **go / park / kill**
