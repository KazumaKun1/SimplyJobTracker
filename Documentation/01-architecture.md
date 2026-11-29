# 1. Architecture

## Targets

| Target | Purpose | Notes |
|---|---|---|
| `SimplyJobTracker` | The iOS app | Swift 6, strict concurrency, `-default-isolation=MainActor`, iOS 18.6 |
| `SimplyJobTrackerWidget` | WidgetKit extension | Built with **Swift 5**; shares four source files with the app (see [05](05-widget-and-app-group.md)) |
| `SimplyJobTrackerTests` | Swift Testing unit tests | In-memory containers, hand-written mocks |
| `SimplyJobTrackerUITests` | XCTest UI tests | Only `AddJobApplicationUITests` |

One SPM dependency: **RevenueCat** (tip jar only). No CocoaPods, SwiftLint, or SwiftFormat.

## Layers

```
┌────────────────────────────────────────────────────────────────┐
│ App entry: SimplyJobTrackerApp                                 │
│   - configures RevenueCat (if key present)                     │
│   - creates SharedModelContainer.shared                        │
│   - creates TabCoordinator(modelContainer:)                    │
│   - .modelContainer(...) injects the container into the env    │
└───────────────┬────────────────────────────────────────────────┘
                │
┌───────────────▼────────────────────────────────────────────────┐
│ Coordinators (@Observable, MainActor)                          │
│   TabCoordinator ─┬─ HomeCoordinator      (path, sheet, alerts)│
│                   └─ SettingsCoordinator  (path, alerts)       │
│   Build views, own view models and services, hold nav state    │
└───────────────┬────────────────────────────────────────────────┘
                │ builds
┌───────────────▼────────────────────────────────────────────────┐
│ Views (SwiftUI)                    View models (@Observable)   │
│   read:  @Query                    call services, map errors   │
│   write: viewModel -> service      to alerts, ask coordinator  │
│                                    to navigate (weak ref)      │
└───────────────┬────────────────────────────────────────────────┘
                │
┌───────────────▼────────────────────────────────────────────────┐
│ Services (protocol + Impl)                                     │
│   JobApplicationService (@ModelActor, background context)      │
│   JobApplicationDeletionService (main context)                 │
│   InterviewService (main context)                              │
│   TipJarService (RevenueCat), ApplicationHealthCheckService    │
└───────────────┬────────────────────────────────────────────────┘
                │
┌───────────────▼────────────────────────────────────────────────┐
│ SwiftData: ModelContainer in App Group (SimplyJobTracker.sqlite)│
│   @Model JobApplication  1 ──cascade──▶ * Interview            │
└────────────────────────────────────────────────────────────────┘
```

## Coordinator pattern

Defined in `Common/Coordinators/Common/`:

- **`NavigationCoordinator`** is a class-bound protocol with an associated `NavigationRoute: Hashable`, a `NavigationPath`, `build(route:)`, and default `navigate(to:)`, `pop()`, `popToRoot()`.
- **`AlertCoordinator`** has `presentAlert: AlertConfig?` plus an `alertQueue`. `presentAlert(_:)` enqueues if one is already showing. `dismissAlert()` clears and then pops the next queued alert in a `Task { @MainActor }` hop, so SwiftUI sees the dismissal before the next presentation.
- **`TabCoordinator`** (`final class`, `@Observable`) holds `selectedTab: AppTab` and the two child coordinators. It is created once, in `SimplyJobTrackerApp.init`, from the shared `ModelContainer`.
- **`HomeCoordinator`** conforms to both protocols. Routes: `HomeRoute` (`.start`, `.applicationDetails(JobApplication)`, `.editApplication(JobApplication)`). Sheets: `HomeSheetRoute` (`.filter(Binding<JobApplicationFilter>)`, `.search([JobApplication])`, `.applicationHealthCheck(JobApplication)`), exposed through `presentedSheet` and `presentSheet`/`dismissSheet`.
- **`SettingsCoordinator`** conforms to both. It has one route (`.start`).

### How views are mounted

`AppCoordinatorView` renders a `TabView` with a `Tab` per `AppTab`. Each tab is a private nested struct (`HomeView`, `SettingsView`) that wraps the coordinator's `build(route: .start)` in a `NavigationStack(path:)`, registers `.navigationDestination(for:)`, and attaches the coordinator's `.alert(...)`. The Home wrapper also attaches `.sheet(item: $coordinator.presentedSheet)` and re-checks health-check availability when `scenePhase` becomes `.active`.

> The nested `HomeView`/`SettingsView` inside `AppCoordinatorView` are *wrappers* and are distinct from the feature screens of the same name (`Features/Home/Main/View/HomeView.swift`, `Features/Settings/View/SettingsView.swift`). Watch for the name shadowing when searching.

### Dependency construction

There is no DI container. Each coordinator holds the `ModelContainer` and lazily builds what it needs (all `@ObservationIgnored lazy var`):

- `HomeCoordinator` builds `JobApplicationServiceImpl(modelContainer:)`, `InterviewServiceImpl(modelContext: container.mainContext)`, `JobApplicationDeletionServiceImpl(modelContext: container.mainContext)`, then `HomeViewModel` and `EditJobApplicationViewModel`. Each view model is a single shared instance for the coordinator's lifetime.
- `ApplicationHealthCheckViewModel` is the exception: it is created fresh each time the health-check sheet is built, with an `ApplicationHealthCheckServiceImpl`.
- `SettingsCoordinator` builds its own `JobApplicationServiceImpl` and `SettingsViewModel` (with `TipJarServiceImpl`).

View models keep a `weak` reference to their coordinator (avoids a retain cycle, since the coordinator owns the view model) and call back for navigation or alerts. They never touch SwiftData or navigation state directly.

## Responsibility rules of thumb

| Concern | Lives in |
|---|---|
| What screen is shown, sheet state, alert queue | Coordinator |
| Calling services, translating errors to alerts, triggering navigation | View model |
| Reading lists/counts, in-memory filtering, derived display data | View (`@Query` + computed properties) |
| Persisting changes, widget reload | Service (with two documented exceptions in [03](03-data-model-and-persistence.md)) |
| Binding model fields to inputs | View, via `@Bindable` and the helpers in `Binding+Extensions.swift` |

## Folder conventions

- **Multi-screen feature** (`Features/Home`): `Coordinators/`, `Model/`, `Services/`, `Intents/` at the feature root, plus one folder per screen: `View/`, `View/Extensions/`, and `ViewModel/` only if the screen owns state.
- **Single-screen feature** (`Features/Settings`): `Coordinators/`, `Services/`, `View/`, `ViewModel/` directly under the feature.
- **Screen view files**: `FeatureNameView.swift` holds only `body`. `FeatureNameView+Extensions.swift` holds subviews as nested types grouped under `// MARK:` sections. Do not create standalone files for screen-local subviews.
- **`Common/`** holds cross-feature code: `Constants`, `Coordinators/Common`, `Enums`, `Extensions`, `Resources` (xcconfig and `SharedModelContainer`), `Services` (including `CSVExport/`), and `Views` (`ScreenContainer`, `HeaderView`, `JobApplicationList`, `UICalendarView+Representable`).

## Known design debt (from TODOs in code)

- `NavigationCoordinator.swift`: "further implement this for arrays of coordinators in `TabCoordinator`". Today the tab list is hard-coded to two concrete coordinators.
- `AppCoordinatorView.swift`: tab wrappers use concrete types on purpose; there is no plan to generalize.
- The `.alert` block is duplicated between the Home and Settings wrappers in `AppCoordinatorView`.
