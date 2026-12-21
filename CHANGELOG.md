# Changelog

Changes to the factory process itself.

## 0.2 (2026-12-21)
- New Phase 2.5 (Setup): choose the app's services by interview (crashes, analytics, ads, subscriptions, backend), then run a setup skill for each. Adds `templates/stack.md`.
- Decision: the non-code automation is a private tool built into the factory as skills, not a product. Skills will be packaged as a Claude Code plugin.
- `app-launch-platform` idea killed as a product; its research feeds the setup skills.

## 0.1 (2026-12-18)
- First draft: five phases (triage, define, design, implement, ship), templates, agent instructions.
