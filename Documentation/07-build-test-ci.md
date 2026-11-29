# 7. Build, Test, Secrets, and CI

## Commands (run from the repo root)

```bash
# Build
xcodebuild -project SimplyJobTracker.xcodeproj -scheme SimplyJobTracker -destination 'generic/platform=iOS Simulator' build

# Test (unit tests: Swift Testing; UI tests: XCTest)
xcodebuild test -project SimplyJobTracker.xcodeproj -scheme SimplyJobTracker -destination 'platform=iOS Simulator,OS=18.6,name=iPhone 16'

# One test
xcodebuild test -project SimplyJobTracker.xcodeproj -scheme SimplyJobTracker -destination 'platform=iOS Simulator,OS=18.6,name=iPhone 16' -only-testing:SimplyJobTrackerTests/<Suite>/<testName>
```

> The test destination (`iPhone 16`, iOS 18.6) must exist on your machine. List valid ones with `xcodebuild -showdestinations -project SimplyJobTracker.xcodeproj -scheme SimplyJobTracker` and swap any listed iOS Simulator into `-destination`, or install the iOS 18.6 runtime from Xcode > Settings > Components.

Requirements: Xcode 26.3+, deployment target iOS 18.6 for the project and all targets. There is a second shared scheme, `SimplyJobTrackerWidgetExtension`.

## Secrets: the RevenueCat key

```
Common/Resources/Config.xcconfig    (committed, REVENUECAT_API_KEY = , then  #include? "Secrets.xcconfig")
Common/Resources/Secrets.xcconfig   (gitignored, holds the real key)
        │
        ▼  build setting INFOPLIST_KEY_REVENUECAT_API_KEY
Info.plist   REVENUECAT_API_KEY = $(REVENUECAT_API_KEY)
        │
        ▼
Constants.revenueCatAPIKey: String?   (nil if missing/blank)
        │
        ▼
SimplyJobTrackerApp.init: configure Purchases only if non-nil
TipJarServiceImpl: throws .notConfigured when !Purchases.isConfigured  ->  Settings shows "Tipping Unavailable"
```

A fresh clone builds and runs with no key. Local setup is `REVENUECAT_API_KEY = <key>` in `Secrets.xcconfig`. The key is embedded in the Info.plist, so it is a *public SDK key*, not a server secret.

## CI

- **Xcode Cloud** is the CI. It replaced an earlier GitHub Actions workflow, so there is no `.github/workflows`.
- `ci_scripts/ci_post_clone.sh` is the only repo-side CI config. It writes `Secrets.xcconfig` from the `REVENUECAT_API_KEY` environment variable at `$CI_PRIMARY_REPOSITORY_PATH/SimplyJobTracker/Common/Resources/`. If you move `Config.xcconfig`/`Secrets.xcconfig`, update this script.

## Tests

| Area | Location | Notes |
|---|---|---|
| Enums | `Enums/JobApplicationStatusTests` | |
| Extensions | `Extensions/{Calendar,Date,String}ExtensionsTests` | |
| Models | `Model/{DateContainer,DateRangeSelection,JobApplicationFilter}Tests` | Filter state logic |
| Services | `Services/` | `JobApplicationServiceImpl`, `InterviewServiceImpl`, `JobApplicationDeletionServiceImpl`, `CSVExporter`, `JobApplicationExportRow`, `ApplicationHealthCheckInput` |
| View models | `ViewModel/` | `EditJobApplication`, `Settings`, `ApplicationHealthCheck` |
| Intents | `Intents/JobApplicationDialogTextTests` | |
| UI | `SimplyJobTrackerUITests/AddJobApplicationUITests` | The only UI test |

- **Mocks** (`SimplyJobTrackerTests/Mocks/`): one per service protocol (`MockJobApplicationService`, `MockInterviewService`, `MockJobApplicationDeletionService`, `MockTipJarService`, `MockApplicationHealthCheckService`).
- **`TestModelContainer.swift`**: `previewContainer()` returns an in-memory `ModelContainer` for `JobApplication` and `Interview`. Use it for any SwiftData-backed test, and never touch the App Group store from tests.
- Coverage is partial. There is **no direct test** of `HomeViewModel`, `HomeCoordinator`, `TipJarServiceImpl`, App Intents `perform()`, or the widget `Provider`. Check the area you're touching and add tests when you extend behaviour.

## Local testing aids

- `Main/Tips.storekit`: StoreKit configuration for the tip jar in the Simulator.
- SwiftUI `#Preview`s construct in-memory containers and a `HomeCoordinator` (see `HomeView`, `EditJobApplicationView`). Reuse that pattern.
- Apple Intelligence features (health check) need an iOS 26 device or simulator with the on-device model available. Without it the sparkles button is hidden.
