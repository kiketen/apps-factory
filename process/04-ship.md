# Phase 4: Ship

**Goal:** published on Google Play, with a way to learn from real users.

- **Input:** a release candidate that passed the Phase 3 gate
- **Output:** a live app, plus a decision on what comes next

## Steps

1. **Store listing (AI):** title, short and long description, keywords informed by the Phase 0 competitor research.
2. **Screenshots:** generated from screenshot tests or the emulator, with captions.
3. **Translations (AI):** listing and in-app strings for the target languages.
4. **Legal:** privacy policy, data safety form.
5. **Release automation:** Gradle Play Publisher or fastlane; internal → closed → production tracks.
6. **Analytics:** confirm the success metric from the spec is being measured.
7. **Retro:** what in the factory process should change? Update `process/` and `CHANGELOG.md`.

## Gate ✅

- [ ] Listing complete in all target languages
- [ ] Privacy policy and data safety form done
- [ ] Success metric measurable
- [ ] Retro written and factory updated
