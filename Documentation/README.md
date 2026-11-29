# SimplyJobTracker: Engineering Documentation

Analysis of the architecture and data flow of SimplyJobTracker, written for maintainers and AI agents. It was derived from reading the source. When code and docs disagree, trust the code and fix the doc.

> `CLAUDE.md` at the repo root holds the short, rule-style guidance for agents (commands, "never do X"). These documents explain the *why* and the *how things connect*. `docs/` (lowercase) is the public site content (privacy policy, support FAQ), so it is not engineering documentation.

## Reading order

| # | File | Read it when you need to... |
|---|------|-----------------------------|
| 1 | [01-architecture.md](01-architecture.md) | Understand targets, folder layout, layers, the coordinator + view-model pattern |
| 2 | [02-data-flow.md](02-data-flow.md) | Trace how a user action, Siri intent, or widget refresh moves through the app |
| 3 | [03-data-model-and-persistence.md](03-data-model-and-persistence.md) | Touch SwiftData models, the shared store, or service/context isolation |
| 4 | [04-features.md](04-features.md) | Work on a specific feature (Home, filters, health check, intents, CSV, tip jar, Settings) |
| 5 | [05-widget-and-app-group.md](05-widget-and-app-group.md) | Change the widget or anything shared between app and widget |
| 6 | [06-concurrency-and-isolation.md](06-concurrency-and-isolation.md) | Fix Swift 6 / MainActor / actor issues |
| 7 | [07-build-test-ci.md](07-build-test-ci.md) | Build, test, configure secrets, understand CI |
| 8 | [08-conventions-and-gotchas.md](08-conventions-and-gotchas.md) | Add code in the house style; avoid known traps; see doc/code discrepancies |

## One-paragraph summary

SimplyJobTracker is an offline-first iOS 18.6+ app (SwiftUI + SwiftData, Swift 6) for tracking job applications and their interviews. Navigation is driven by `@Observable` **coordinators** (no DI framework, each feature builds its own dependencies). Screens read data directly with `@Query`, while all writes go through **services** that save and then reload the home-screen widget's timelines. Data lives in a SwiftData store inside an **App Group** container so the app, the WidgetKit extension, and App Intents (Siri/Shortcuts) all see the same rows. Extras: an on-device AI "health check" (Apple FoundationModels, iOS 26+), CSV export, and a RevenueCat tip jar.

## Quick map

```
SimplyJobTracker/            App target
  Main/                      @main app + AppCoordinatorView (TabView)
  Common/                    Shared coordinators, enums, extensions, services, views, config
  Features/Home/             Main feature: list, details, edit, filter, search, intents, health check
  Features/Settings/         Tip jar, CSV export, erase data
SimplyJobTrackerWidget/      WidgetKit extension (reads the shared store)
SimplyJobTrackerTests/       Swift Testing unit tests + mocks
SimplyJobTrackerUITests/     XCTest UI test (add-application flow only)
ci_scripts/                  Xcode Cloud post-clone script (writes the RevenueCat key)
docs/                        Public privacy policy and support FAQ (not engineering docs)
Documentation/               You are here
```
