# CLAUDE.md: <App name>

Android app built through the Apps Factory process. The spec, screens and tokens in `docs/` are the source of truth.

## Read first
- `docs/spec.md`: what to build and what NOT to build
- `docs/screens/`: one spec per screen, all states
- `docs/design-tokens.md`: never hardcode colors, sizes or fonts
- `docs/slices/`: the current slice you are working on

## Stack
Kotlin · Jetpack Compose · Material 3 · Hilt · Room · Navigation Compose · Coroutines/Flow

## Architecture
- Single-activity, Compose navigation
- MVVM with unidirectional data flow: `UiState` data class + `onEvent()` in the ViewModel
- Layers: `data` (repositories, Room, remote) → `domain` (use cases, only when logic is non-trivial) → `ui` (screens, ViewModels)
- Package by feature: `feature/<name>/{data,domain,ui}`

## Conventions
- Every screen has a stateless `XxxScreen(uiState, onEvent)` plus a `@Preview` for each state
- Strings in `strings.xml`, never hardcoded
- No new dependency without asking

## Analytics
- All tracking goes through the `AnalyticsTracker` interface. Never call PostHog or Firebase directly from features.
- Implementation follows the factory analytics standard (`apps-factory/process/02.5-setup.md`): PostHog is initialized only after the Remote Config flag `analytics_posthog_enabled` resolves on the splash screen (bundled default `true`; first-launch fetch with a 1.5 s timeout), and only if the flag is true and the user has consented. Events before that are queued in memory and flushed or dropped. Flag changes apply on the next launch. Automatic capture off. Firebase Analytics receives every event.

## Commands
```bash
./gradlew build                 # compile everything
./gradlew test                  # unit tests
./gradlew connectedAndroidTest  # instrumented tests
./gradlew lint ktlintCheck      # static checks
./gradlew verifyRoborazziDebug  # screenshot tests
```

## Workflow per slice
1. Read the slice file. Plan, and wait for approval.
2. Write failing tests from the acceptance criteria.
3. Implement until all commands above pass.
4. Never mark a slice done with failing tests or lint.
5. Anything outside the slice's scope: note it, don't build it.
