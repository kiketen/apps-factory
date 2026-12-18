# Phase 2: Design

**Goal:** every screen defined, in every state, plus a design system that maps directly onto Compose.

- **Input:** approved `spec.md`
- **Output:**
  - `apps/<app-slug>/flows.md`: user flows and screen inventory
  - `apps/<app-slug>/design-tokens.md`: colors, typography, spacing, shapes (Material 3)
  - `apps/<app-slug>/screens/<screen>.md`: one screen spec per screen
  - Visuals: Figma file **or** Compose `@Preview`s (see below)

## Steps

1. **Flows → inventory.** From the user stories, derive every flow and the list of screens with the navigation between them.
2. **Design tokens.** Define a Material 3 theme once (`templates/design-tokens.md`).
3. **Screen specs.** For each screen, fill `templates/screen-spec.md`. **All states are mandatory:** empty, loading, error, content.
4. **Visuals.** Pick one track per app:
   - **Track A: Figma.** Design (AI-assisted) in Figma; Claude Code later reads frames through the Figma MCP server. Choose this when visual polish matters.
   - **Track B: Compose-first.** AI turns screen specs into Composables with `@Preview` for every state. Choose this for standard Material MVPs.
5. **Prototype test (optional, recommended).** Show a clickable prototype to 3–5 people. Log findings in `screens/_feedback.md`.

## Prompt

> Run Phase 2 for `<app-slug>`. From `spec.md`, write `flows.md` with the screen inventory, propose `design-tokens.md`, then write one screen spec per screen covering all states. Ask me which visual track (Figma or Compose-first) before producing visuals.

## Gate ✅

- [ ] Every user story maps to at least one screen
- [ ] Every screen spec covers empty / loading / error / content
- [ ] Tokens defined; no hardcoded colors or sizes in visuals
- [ ] Visuals exist for every screen and state
- [ ] Human approves the look and feel
