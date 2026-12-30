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
- Implementation follows the factory analytics standard (`apps-factory/process/02.5-setup.md`): PostHog always initialized but opted out, automatic capture off; events sent to PostHog only when the Remote Config flag `analytics_posthog_enabled` is true (bundled default `true`; first-launch fetch on the splash screen with a 1.5 s timeout) and the user has consented. Firebase Analytics receives every event.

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
