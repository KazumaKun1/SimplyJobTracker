# CLAUDE.md

Guidance for Claude Code when working in this repo. Detailed explanations live in [`Documentation/`](Documentation/README.md). Read the relevant file there before changing an area, and keep it updated when behaviour changes. If code and docs disagree, trust the code and fix the doc.

## Commands

Xcode project, no CocoaPods/SwiftLint/SwiftFormat. One SPM dependency: `RevenueCat`. Run from the repo root.

```bash
# Build
xcodebuild -project SimplyJobTracker.xcodeproj -scheme SimplyJobTracker -destination 'generic/platform=iOS Simulator' build

# Test (unit tests: Swift Testing; UI tests: XCTest)
xcodebuild test -project SimplyJobTracker.xcodeproj -scheme SimplyJobTracker -destination 'platform=iOS Simulator,OS=18.6,name=iPhone 16'

# Single unit test
xcodebuild test -project SimplyJobTracker.xcodeproj -scheme SimplyJobTracker -destination 'platform=iOS Simulator,OS=18.6,name=iPhone 16' -only-testing:SimplyJobTrackerTests/<Suite>/<testName>
```

The test destination must be an installed simulator. Run `xcodebuild -showdestinations -project SimplyJobTracker.xcodeproj -scheme SimplyJobTracker` and substitute any listed iOS Simulator for `-destination`, or install the iOS 18.6 runtime from Xcode > Settings > Components.

Secrets, CI, and test layout: [07-build-test-ci.md](Documentation/07-build-test-ci.md).

## Where to look

| Topic | Doc |
|---|---|
| Layers, coordinators, view models, folder layout | [01-architecture.md](Documentation/01-architecture.md) |
| How actions, intents, and widget refreshes flow | [02-data-flow.md](Documentation/02-data-flow.md) |
| Models, shared store, which service uses which context | [03-data-model-and-persistence.md](Documentation/03-data-model-and-persistence.md) |
| Feature behaviour (health check, intents, CSV, tip jar) | [04-features.md](Documentation/04-features.md) |
| Widget, shared files, App Group | [05-widget-and-app-group.md](Documentation/05-widget-and-app-group.md) |
| Swift 6 / MainActor / actor rules | [06-concurrency-and-isolation.md](Documentation/06-concurrency-and-isolation.md) |
| Conventions, gotchas, known discrepancies | [08-conventions-and-gotchas.md](Documentation/08-conventions-and-gotchas.md) |

## Hard rules (do not break these)

- iOS 18.6 deployment target everywhere. Swift 6, strict concurrency, `-default-isolation=MainActor`: opt out (`actor`/`nonisolated`) only for intentional background work. The widget target builds with Swift 5.
- **Every mutation in `JobApplicationServiceImpl` ends with `WidgetCenter.shared.reloadAllTimelines()`.** The widget timeline policy is `.never`, so a missed reload leaves it stale.
- Follow the isolation of the service you extend. Don't fold `JobApplicationDeletionService` (main context) into the `@ModelActor` service. Don't copy the two intentional exceptions (status save in `EditJobApplicationView`, direct `isFavorite` toggle in `ApplicationDetailsView`).
- Never touch `Purchases.shared` without the `Purchases.isConfigured` guard. `Constants.revenueCatAPIKey` is `String?`.
- Preserve `CSVExporter.escape` formula-injection prefixing (`=`, `+`, `-`, `@`).
- Keep the health check's precomputed "recency signal" rather than leaving day math to the on-device model.
- View models hold a `weak` coordinator and never touch SwiftData or navigation state directly.
- The app must keep writing through `SharedModelContainer.shared` (App Group store), or the widget and intents see stale or empty data.
- `JobApplicationStatus.swift`, `SharedModelContainer.swift`, `JobApplication.swift`, `Interview.swift` belong to both app and widget targets. If you rename or move one, re-check target membership in Xcode. Status color assets are duplicated in both asset catalogs.

## Conventions

- Each screen is `FeatureNameView.swift` (just `body`) plus `FeatureNameView+Extensions.swift` with subviews as nested types under `// MARK:`. No standalone files for screen-local subviews.
- Feature-specific services go in the feature's `Services/`, not `Common/Services`.
- Match Home's VoiceOver support in new Home UI. UI strings are hardcoded English (no localization).
- Add or extend a mock in `SimplyJobTrackerTests/Mocks/` and a test when changing a service or view model. Use the in-memory `previewContainer()` in tests, never the App Group store.
- After changing architecture, data flow, or conventions, update the matching file in `Documentation/`.
