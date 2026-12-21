# Pitch: App Launch Platform (working name)

**Slug:** `app-launch-platform`  ·  **Date:** 2026-12-18  ·  **Status:** killed

## One-liner
A platform that helps indie mobile developers create and monetise apps faster by handling everything around an app that isn't the code itself.

## Problem
Setting up everything around an app is slow, repetitive work that has to be redone for every app. Enrique's own time per app:

| Task | Time per app |
|---|---|
| AdMob setup | 2 days |
| Screenshots and main store listing | 2 days |
| RevenueCat setup | 1 day |
| Firebase setup | 0.5 days |
| **Total** | **~5.5 days** |

**Today:** done by hand, going into each platform's console (AdMob, RevenueCat, Firebase, Play Console) for every app.

**Desired:** connect to those tools automatically and set them up with no manual process.

## Target user
- Indie mobile developers on any stack (Android and iOS; native, Flutter, React Native)
- Builders who make apps with AI / vibe-coding tools and lack the publishing and monetisation know-how

**First version is for:** indie mobile developers. AI / vibe-coding builders come later.

## Why me / why now
12 years as an Android developer, building his own apps alongside, so he knows first-hand how time-consuming these processes are. **Why now (from research):** AI coding agents can now drive platform APIs directly, and vendors are opening up for it. RevenueCat ships an MCP server and a Stripe Projects CLI integration that provisions an account, project and keys in one command.

## Differentiator
**Proposed:** the only tool that wires an existing app's monetisation stack (AdMob, RevenueCat, Firebase) end to end in minutes, run by the developer's own AI agent with their own credentials. Android-first, any project (no template lock-in). _(To be confirmed by Enrique.)_

**Scope as stated by Enrique:**
- Before building: crashes, analytics, ads, RevenueCat, backend
- Building: skills
- After building: main store listing, publishing to the stores, answering reviews, ASO

## Monetization
Sold as a product from day one. Model and price not decided yet; to be informed by competitor research.

## Competitors
| Product | What it covers | Model | Gap vs this idea |
|---|---|---|---|
| **Forvibe** | Listings, localization, screenshots, legal pages, landing pages, IAP pricing, reviews inbox; web + macOS. Claims ~1,000 devs | Freemium (free tier: 1 project, 200 AI credits) | No ads, analytics or crash setup. Closest overall competitor for the "after build" half |
| **Push My App** | AI ASO listings, screenshots, publishing to both stores, privacy/support pages | SaaS, price not public | Listings only. Very small traction (2 upvotes on Product Hunt) |
| **KAppMaker CLI** | One command: Firebase project + apps, App Store Connect app, Play listing + subscriptions + data safety, Adapty, Fastlane publish; ships a Claude Code skill | CLI tied to its own KMP template | Closest to the "before build" half, but locked to its template and Adapty, not RevenueCat. ~6 weekly npm downloads |
| **Kickstart** (Hacking with Swift) | ASC metadata, keywords, pricing, reviews, Apple Ads, analytics, launch plan; macOS | Paid Mac app | iOS only |
| **ASO.dev / AppTweak / AppFollow** | ASO, keywords, review management | Freemium to expensive SaaS | Established for ASO and reviews; no setup automation |
| **RevenueCat MCP / CLI** | Creates RevenueCat apps, products, entitlements, offerings, paywalls from an AI agent | Free with RevenueCat | Covers RevenueCat itself very well already; does not create products in the stores |

**Takeaways**
- The "after build" half (listing, screenshots, localization, reviews, ASO) is **crowded** and moving fast.
- The "before build" half (**AdMob + RevenueCat + Firebase wiring**) has almost no product. That's also where your biggest pain is (AdMob: 2 days).
- Nobody found does AdMob setup automation.

## API feasibility (research)
| Platform | Automatable? | Notes |
|---|---|---|
| Firebase | ✅ Yes | Management API / CLI create projects and register apps (KAppMaker does it) |
| RevenueCat | ✅ Yes | API v2 creates apps, products, entitlements, offerings. Store products still created in Play Console / ASC |
| AdMob | ⚠️ Partly | API v1beta can create apps and ad units, but **access is limited and may need AdMob account-manager approval** |
| Google Play | ⚠️ Partly + **ToS risk** | Listings, screenshots, IAPs, releases and review replies are in the API. Creating the app itself is not. **Google's API usage page says not to use the APIs to offer a developer service or tool that creates, uploads, publishes, distributes or updates apps**, under threat of account suspension |
| App Store Connect | ⚠️ Partly | Metadata, IAPs, pricing yes. **Creating the app record is not in the official API** (only via unofficial endpoints that can break) |

**Implication for the product shape:** a hosted SaaS holding customers' Play credentials and publishing for them is risky under Google's terms. The safer shape is a tool **the developer runs with their own credentials**: a CLI, agent skills or an MCP server. This needs a proper ToS check (not legal advice).

## Kill criteria
None for building it: Enrique will use it for his own apps regardless. The open question is whether to **productize** it, i.e. whether it helps other developers and can be monetised.

**Productize only if** (proposed, to be confirmed): a minimum number of indie devs join a waitlist or commit to pay after seeing a demo of the monetisation-setup wedge.

## Score (1–5)
| Criterion | Score | Note |
|---|---|---|
| Pain intensity | 4 | ~5.5 days per app on four tasks, repeated every app |
| Market gap | 3 | Listings/ASO crowded (Forvibe, Push My App, ASO tools); monetisation setup nearly empty |
| Feasibility for a solo dev | 3 | Firebase and RevenueCat easy; AdMob access gated; Play ToS forces a user-run architecture |
| Monetization potential | 3 | Indie devs are price-sensitive; free RevenueCat MCP and Forvibe's free tier set low price anchors |
| Personal motivation | 5 | You'll use it on every app regardless |
| **Total** | **18/25** | |

## Verdict
**Recommendation: go**, with a narrower wedge than the original list.

1. **Start with monetisation setup** (AdMob + RevenueCat + Firebase for an existing Android project). It's your biggest pain, the least crowded area, and every step can run on the developer's own credentials.
2. **Build it as a user-run tool** (CLI / agent skills / MCP), not a hosted service that publishes for people. That avoids the Google Play ToS problem and fits how indie devs already work with AI agents.
3. **Leave listings, screenshots, reviews and ASO for later.** Forvibe already does much of it. Revisit once the wedge has users.
4. **Validate early:** use it on your own next app, then show a demo to other devs before building the paid version.

**Human decision (2026-12-21): kill as a product.** Enrique will build it as a private tool inside the apps factory instead: Phase 2.5 (Setup) skills for the services, plus Phase 4 skills for listing, publishing, reviews and ASO. Using his own account and credentials, the Google Play terms issue does not apply.
