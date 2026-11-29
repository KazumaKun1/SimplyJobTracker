# 3. Data Model and Persistence

## Models (`Features/Home/Model/`)

### `JobApplication` (`@Model`)

| Property | Type | Notes |
|---|---|---|
| `id` | `UUID` | `@Attribute(.unique)`; used by `JobApplicationEntity` for App Intents |
| `status` | `JobApplicationStatus` | `String` raw-value enum: `applied`, `interviewing`, `offer`, `rejected`, `ghosted` |
| `role`, `company` | `String?` | Empty text maps to `nil` via `Binding<String?>.unwrapped` and `String?.nilIfEmpty` |
| `overallExperience`, `feeling` | `String?` | Free text |
| `rating` | `Int?` | 1-5 stars |
| `date` | `Date` | Date applied. Defaults to `.now`. Drives sorting, the 7-day strip, and date filters |
| `isFavorite` | `Bool` | Default `false` |
| `interviews` | `[Interview]` | `@Relationship(deleteRule: .cascade, inverse: \Interview.jobApplication)` |

### `Interview` (`@Model`)

`jobApplication: JobApplication?` (inverse), `title: String?`, `date: Date`, `descriptionContent: String?`, `sortOrder: Int`, `sortTiebreaker: UUID`. Ordering is manual: sort by `sortOrder`, then by `sortTiebreaker.uuidString` (`Interview.orderedComparator`). The tiebreaker only keeps ordering stable if two rows share a `sortOrder`.

### Non-persisted models

- `JobApplicationFilter` / `DateContainer` / `DateRangeSelection`: in-memory UI state for Home filtering.
- `JobApplicationEntity` (App Intents), `JobApplicationExportRow` (CSV), `ApplicationHealthCheckInput` (LLM), `NewJobApplicationInput` (Siri "add"): value-type snapshots that decouple other subsystems from the `@Model` class.

### `JobApplicationStatus`

Lives in `Common/Enums` and conforms to `Codable` (so SwiftData can store it) and `AppEnum` (so Siri can use it). It maps each case to an asset-catalog colour. It is **shared with the widget target**, and the colour assets are duplicated in both catalogs.

## The store

`SharedModelContainer.shared` (`Common/Resources/SharedModelContainer.swift`) is a static, lazily created `ModelContainer`:

- Schema: `Schema([JobApplication.self])`. `Interview` is picked up through the relationship.
- Location: `<App Group container>/SimplyJobTracker.sqlite`, where the group is `Constants.appGroupID` (`group.arviejhay.SimplyJobTracker`).
- Failure mode: **`fatalError`** if the App Group container is missing or the container can't be created. There is no fallback store. Consider this when changing entitlements or provisioning.
- There is no `VersionedSchema` or migration plan. SwiftData's automatic lightweight migration applies, so adding optional or defaulted properties is safe, while renames and type changes are risky. Add a migration plan before any breaking model change.

Who uses it:

| Consumer | How |
|---|---|
| App | `SimplyJobTrackerApp` -> `.modelContainer(...)` and the coordinators |
| Widget | `ModelContext(SharedModelContainer.shared)` in `Provider` |
| App Intents | `JobApplicationServiceImpl(modelContainer: SharedModelContainer.shared)` and `ModelContext(container)` in the entity query |

## Contexts and services at a glance

SwiftData `ModelContext` is not `Sendable`, so each service pins itself to one context. This is why the services look inconsistent: **follow the isolation of the service you extend.**

| Service | Isolation | Context | Widget reload | Used for |
|---|---|---|---|---|
| `JobApplicationService` / `JobApplicationServiceImpl` | `protocol: Actor`; `@ModelActor actor` | Background (actor-owned) | **Yes, on every mutation** | Create, delete all, Siri counts/latest, CSV export |
| `JobApplicationDeletionService` / `...Impl` | `protocol: AnyObject`; `final class` (MainActor by default) | `modelContainer.mainContext` | Yes | Delete one application from the edit screen |
| `InterviewService` / `InterviewServiceImpl` | `protocol: AnyObject`; `final class` | `modelContainer.mainContext` | No (the widget doesn't show interviews) | Add, delete, reorder interviews |
| `TipJarService` / `TipJarServiceImpl` | `actor` | n/a (RevenueCat) | n/a | Tip packages and purchase |
| `ApplicationHealthCheckService` / `...Impl` | `@available(iOS 26)`, `actor` | n/a (FoundationModels) | n/a | AI assessment |

### Documented exceptions (do not "fix" or extend)

1. **`EditJobApplicationView` saves status changes itself** (`modelContext.save()` plus widget reload in `.onChange`). Status changes need an immediate, synchronous save so the widget is right. Do not spread this pattern.
2. **`ApplicationDetailsView` toggles `isFavorite` directly on the model.** Autosave handles persistence and the widget doesn't show favorites.
3. **Deletion has its own main-context service.** A background-context delete left stale rows in `@Query` when the bound model had unsaved edits.

### Mutation checklist

When adding a write that changes something the widget shows (anything affecting **status counts or the total**):

1. Put it on `JobApplicationServiceImpl` (or the main-context deletion service when the model is being edited in the UI).
2. End with `try modelContext.save()` then `WidgetCenter.shared.reloadAllTimelines()`.
3. Add or extend a mock in `SimplyJobTrackerTests/Mocks/` and a test in `Services/`.

### Behavioural quirks worth knowing

- `countApplications(status:)` fetches **all** rows and filters in memory. A `TODO` notes that `fetchCount` with an enum predicate wasn't workable.
- `exportCSVFile` calls `modelContext.rollback()` first, so the actor's context drops stale in-memory state and reads what the main context last saved.
- CSV export includes only an interview **count**, not interview details. `JobApplicationExportRow` is the decoupling layer.
- Date-range filters compare `startOfDay(application.date)` against the range, so presets are day-granular, not time-granular.
