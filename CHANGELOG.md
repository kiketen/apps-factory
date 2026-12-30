# Changelog

Changes to the factory process itself.

## 0.3.1 (2026-12-30)
- Analytics: PostHog is now initialized only after the flag resolves, and only if the flag is true and the user consented (replaces "always initialized, opted out"). Early events are queued in memory; flag changes apply on the next launch.

## 0.3 (2026-12-30)
- Analytics standard decided: PostHog (EU, one project per app, billing limits at $0) + Firebase Analytics. PostHog sampling through a Remote Config flag checked at track time, default `true`, first-launch fetch on the splash screen with a 1.5 s timeout; SDK always initialized but opted out with automatic capture off.
- App template: `AnalyticsTracker` rules added.

## 0.2 (2026-12-21)
- New Phase 2.5 (Setup): choose the app's services by interview (crashes, analytics, ads, subscriptions, backend), then run a setup skill for each. Adds `templates/stack.md`.
- Decision: the non-code automation is a private tool built into the factory as skills, not a product. Skills will be packaged as a Claude Code plugin.
- `app-launch-platform` idea killed as a product; its research feeds the setup skills.

## 0.1 (2026-12-18)
- First draft: five phases (triage, define, design, implement, ship), templates, agent instructions.
