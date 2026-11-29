# 2. Data Flow

Core rule: **reads are reactive (`@Query`), writes are explicit (service, then save, then widget reload).**

```
            ┌───────────────── read ─────────────────┐
            ▼                                        │
  View (@Query) ── user action ──▶ ViewModel ──▶ Service ──▶ ModelContext.save()
     ▲                                  │                         │
     │                                  └─ error ─▶ Coordinator   ├─▶ SQLite (App Group)
     └──────── SwiftData change notification ◀──────────────────  └─▶ WidgetCenter.reloadAllTimelines()
```

## Read paths

| Consumer | Mechanism | Notes |
|---|---|---|
| `HomeView` | `@Query(sort: \.date, .reverse) var jobApplications` | Main-context fetch. Status counts, 7-day activity, and filtering are all computed in memory from this array |
| `SettingsView` | `@Query var applications` | Used only for the entry count and enable/disable of export and erase |
| `ApplicationDetailsView` / `EditJobApplicationView` | Receive a `JobApplication` reference through the route | `@Bindable` in Edit. Interviews are read from `jobApplication.interviews` and sorted with `Interview.orderedComparator` |
| Widget `Provider` | A fresh `ModelContext(SharedModelContainer.shared)` and a `FetchDescriptor<JobApplication>()` | Counts per status. Timeline policy `.never` |
| App Intents | `JobApplicationServiceImpl(modelContainer: SharedModelContainer.shared)`; `JobApplicationEntityQuery` uses `ModelContext(container)` | Runs outside the UI; see below |
| Health check | `ApplicationHealthCheckInput(jobApplication:)` snapshots the model into plain values | The LLM never sees `@Model` objects |

### Filtering (Home)

`JobApplicationFilter` is a plain struct held as `@State` in `HomeView`:

```
filter.status       (tile tap, or filter sheet)
filter.isFavorite   (filter sheet)
filter.dateContainer.selection  .none | .single(Date) | .range(ClosedRange<Date>)
        ▲ set by tapping a day in the 7-day activity strip, or by preset/custom in the filter sheet
```

`HomeView.filteredApplications` applies all three predicates in memory (`Calendar.isDate(_:inSameDayAs:)` for single dates, `startOfDay` plus `ClosedRange.contains` for ranges). The filter sheet receives a `Binding<JobApplicationFilter>` carried inside `HomeSheetRoute.filter`, so edits in the sheet mutate `HomeView`'s state directly. Search is separate: `SearchView` receives a snapshot `[JobApplication]` and does a substring search on role and company itself.

## Write paths

### A. Create an application (the "+" button)

1. `HomeView` calls `Task { await viewModel.createApplication() }`.
2. `HomeViewModel.createApplication()` calls `service.createJobApplication()` (an `actor` method, so `await`).
3. `JobApplicationServiceImpl` (`@ModelActor`, own background `ModelContext`) inserts a default `JobApplication` (status `.applied`, date now), saves, and calls `WidgetCenter.shared.reloadAllTimelines()`.
4. SwiftData propagates the change, the main-context `@Query` updates, and the new card appears.
5. On error, the view model builds an `AlertConfig` from `JobTrackerError.generalError` and calls `coordinator?.presentAlert(...)`.

The app creates an empty row first and the user fills it in on the edit screen. There is no "new application" form.

### B. Open, view, edit

- Tapping a card calls `HomeViewModel.editApplicationTapped`, which dismisses any sheet and navigates to `.applicationDetails(application)`.
- Details has an "Edit" toolbar button that calls `EditJobApplicationViewModel.showEditJobApplication`, which navigates to `.editApplication`.
- **Field edits** (role, company, notes, rating, feeling, date, interview title/description) mutate the `@Bindable` model directly on the **main context**. SwiftData autosaves. There is no explicit save and no widget reload, because the widget only shows status counts.
- **Status edits** are the exception: `EditJobApplicationView` has `.onChange(of: jobApplication.status)` which runs `modelContext.save()` followed by `WidgetCenter.shared.reloadAllTimelines()` directly in the view. This is an intentional exception. Do not copy it.
- **Favorite toggle** in `ApplicationDetailsView` flips `jobApplication.isFavorite` directly (autosave, no widget reload).

### C. Interviews

`EditJobApplicationViewModel` forwards to `InterviewServiceImpl` (main `ModelContext`, `try modelContext.save()`):

- `addInterview` inserts an `Interview` with `sortOrder = max + 1` and appends it to the parent.
- `deleteInterview` deletes it.
- `moveInterview` re-normalizes `sortOrder` to `0..<n` using `Interview.orderedComparator`, then swaps with the neighbour.

No widget reload happens here, because the widget does not show interview data.

### D. Delete an application

`EditJobApplicationView` shows a confirmation alert, then `viewModel.deleteJobApplication(_:)` calls `JobApplicationDeletionServiceImpl` (**main** context: delete, save, widget reload) and then `coordinator?.popToRoot()`.

> Why a separate main-context service? Deleting through the background `@ModelActor` left the row in the `@Query` list when the `@Bindable` model had unsaved edits. Do not merge it into `JobApplicationServiceImpl`.

### E. Settings

| Action | Flow |
|---|---|
| **Export CSV** | `SettingsViewModel.generateCSVFile()` sets `exportState = .generating`, runs `jobApplicationService.exportCSVFile()` in parallel with a 1-second minimum delay (for UX), and sets `.ready(CSVExportItem(fileURL:))`. `SettingsView` passes the item to `ShareLink`. The service does `modelContext.rollback()`, fetches all rows sorted by date, maps them to `JobApplicationExportRow`, and `CSVExporter.writeToTemporaryFile` writes `SimplyJobTracker-Export-<ts>-<uuid>.csv` to the temp directory. Empty data throws `JobApplicationServiceError.emptyRecords`, which shows a "Nothing to Export" alert. `resetExportStateIfNeeded()` (on appear) and `eraseData()` delete the temp file. |
| **Erase all data** | Confirmation alert, then `eraseData()` runs `jobApplicationService.deleteAllJobApplications()` (`modelContext.delete(model:)`, save, widget reload), removes any ready export file, and resets `exportState`. An `isErasing` flag disables the buttons. |
| **Tip jar** | `.task { loadPackages() }` calls `TipJarServiceImpl.fetchPackages()` (RevenueCat offerings, guarded by `Purchases.isConfigured`). On failure `packages = []` and the UI shows "Tipping Unavailable". `purchase(_:)` returns `!userCancelled`, and success shows a 5-second thank-you banner. A thrown error shows a "Tip Didn't Go Through" alert. |

### F. Siri / Shortcuts (App Intents)

Intents run via `perform()` without the coordinator layer:

```
Siri/Shortcuts ─▶ AppIntent.perform()
                    ├─ AddJobApplicationIntent    ─▶ JobApplicationServiceImpl(SharedModelContainer.shared).createJobApplication(input) ─▶ save + widget reload
                    ├─ CountApplicationIntent     ─▶ service.countApplications(status:)       (fetch all, filter in memory)
                    ├─ LatestApplicationIntent    ─▶ service.getLatestApplication() ─▶ JobApplicationEntity ─▶ requestConfirmation ─▶ summary dialog
                    └─ ApplicationSummaryIntent   ─▶ JobApplicationEntity.summaryDialog (entity resolved via JobApplicationEntityQuery)
```

Because intents write through the same service and store, the Home list (`@Query`) and the widget pick the data up like any other write. `JobApplicationEntity` is a value-type snapshot (`id`, `role`, `company`, `status`, `dateApplied`), kept separate from the `@Model` so it is `Sendable`-friendly and decoupled from SwiftData.

### G. AI health check (iOS 26+)

```
ApplicationDetailsView toolbar ✨ (only if coordinator.isHealthCheckAvailable)
  ─▶ coordinator.presentSheet(.applicationHealthCheck(app))
  ─▶ HomeCoordinator.build(sheet:)  (iOS 26 gate) creates ApplicationHealthCheckViewModel(service: ApplicationHealthCheckServiceImpl(), jobApplication:)
  ─▶ runAssessment(): state .loading
       ─▶ ApplicationHealthCheckInput(jobApplication)       // pure value snapshot, days computed here
       ─▶ service.assessHealth(for:)                         // LanguageModelSession, generating: ApplicationHealthAssessment
       ─▶ state = .loaded(assessment) | .failed
```

It is entirely on-device, read-only, and does not write to SwiftData.

## Widget refresh loop

```
count-affecting write ─▶ WidgetCenter.shared.reloadAllTimelines()
                        └▶ Provider.getTimeline ─▶ fetch counts from shared store ─▶ Timeline([entry], policy: .never)
```

Because the policy is `.never`, **a missed `reloadAllTimelines()` call means a stale widget until the next reload from anywhere.** This is why every service method that creates, deletes, or changes the status of an application (`JobApplicationServiceImpl`, `JobApplicationDeletionServiceImpl`, plus the status `.onChange` in `EditJobApplicationView`) ends with a reload.

`InterviewServiceImpl` (add, delete, move) deliberately does **not** reload. The widget shows only status counts, so interview changes can't make it wrong. If the widget ever displays interview data, add a reload there too.

## Error flow

All services `throw`. View models catch and call `coordinator?.presentAlert(AlertConfig)`. Most use `JobTrackerError.generalError` ("Oops! Something is wrong." plus a recovery suggestion), while Settings uses specific titles and messages. The alert is rendered by the tab wrapper in `AppCoordinatorView`, and queued alerts show one after another.
