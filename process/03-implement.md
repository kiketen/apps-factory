# Phase 3: Implement

**Goal:** a working app, built in vertical slices by an AI agent, with tests as the definition of done.

- **Input:** approved spec, screens and tokens
- **Output:** the app's own repository, built slice by slice

## Setup (once per app)

1. Create the app repo (e.g. `kiketen/<app-slug>`).
2. Copy `apps/<app-slug>/` into its `docs/`.
3. Copy `templates/app-CLAUDE.md` to the repo root as `CLAUDE.md` and adjust it.
4. Scaffold the project: Kotlin, Compose, Material 3, Hilt, Room, Navigation, plus test setup (JUnit, Turbine, Compose UI tests, Roborazzi or Paparazzi for screenshots).
5. Set up CI (GitHub Actions): build, unit tests, lint, screenshot tests on every PR.

## Slicing

Break the spec into **vertical slices**: thin end-to-end features (data → domain → ViewModel → UI). One slice = one PR. Use `templates/slice.md`, stored as `docs/slices/NN-<name>.md`.

Order: the core loop first, then supporting features, then polish.

## Loop per slice

1. **Plan:** the agent writes a plan in plan mode; the human approves it.
2. **Tests first:** acceptance criteria → failing unit / UI tests.
3. **Implement** until `./gradlew build test lint` passes.
4. **Visual check:** screenshot tests compared against the design.
5. **PR:** the human reviews the diff and merges.

## Scaling autonomy

- Independent slices can run in parallel (git worktrees / subagents).
- Hooks enforce formatting and run tests on every change.
- Once trust is built, the agent can open PRs on its own; the human only reviews.

## Gate ✅ (per release)

- [ ] All MVP slices merged
- [ ] All acceptance tests pass in CI
- [ ] Manual smoke test on a real device
- [ ] No crashes in a short internal test track run
