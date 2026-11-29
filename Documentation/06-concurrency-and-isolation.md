# 6. Concurrency and Isolation

The app is built with **Swift 6 strict concurrency** and `-default-isolation=MainActor` (app target). The widget target uses Swift 5.

## Rules in effect

- **Every type is `@MainActor` by default.** That covers coordinators, view models, views, the `@Model` classes, and plain structs and enums declared in the app target. To escape it you must say so: `actor`, `@ModelActor`, or `nonisolated`.
- Opt out only for intentional background work or for code that must be callable from non-main contexts (App Intents, value helpers used inside actors).

## Where the opt-outs are

| Spot | Mechanism | Why |
|---|---|---|
| `JobApplicationServiceImpl` | `@ModelActor actor` | Background `ModelContext` for writes, Siri, export |
| `JobApplicationService` protocol | `: Actor` | So view models `await` it |
| `TipJarServiceImpl`, `ApplicationHealthCheckServiceImpl` | `actor` | Keep network/LLM work off main |
| `CSVExporter`, `JobApplicationExportRow.init(from:)` | `nonisolated` | Called from inside the `@ModelActor`; must not hop to main |
| `JobApplicationStatus.title`, `typeDisplayRepresentation`, `caseDisplayRepresentations` | `nonisolated` | Needed by App Intents and non-main callers |
| `HomeRoute`, `SettingsRoute` | `nonisolated enum` | Navigation routes need `Hashable` conformance usable off main (`NavigationPath`) |
| `JobApplicationDialogText` | `nonisolated enum` | Pure string helpers used from intents |
| `ApplicationHealthCheckServiceImpl.instructions` / `prompt` / `recencySignal` | `nonisolated static` | Called inside the actor |

## Patterns to follow

- **Don't pass `@Model` objects across isolation boundaries.** Cross as value snapshots: `JobApplicationEntity`, `JobApplicationExportRow`, `NewJobApplicationInput`, `ApplicationHealthCheckInput`. (The existing exception is passing `JobApplication` to *main-context* services, which stay on the main actor.)
- **Two contexts, one store.** The `@ModelActor` context and `mainContext` see each other's saved changes through the store, but unsaved in-memory edits on the main context are invisible to the actor. That is why `exportCSVFile` rolls back first and why deleting an edited model must use the main context.
- **App Intents** call `await JobApplicationServiceImpl(modelContainer: SharedModelContainer.shared)`. Reading `SharedModelContainer.shared` from a non-main context needs `await` because of default MainActor isolation (see `JobApplicationEntityQuery.getContext`).
- **View models are `@Observable class` (MainActor)** with `weak` coordinators. UI mutations (`exportState`, alerts) happen on main automatically after `await` returns.
- **Timers/delays**: `thankYouTask` (5 s banner) and the export minimum delay (`async let minimumDelay = Task.sleep(1s)`) are structured around cancellation. Preserve `Task.isCancelled` checks.
- **`AlertCoordinator.dismissAlert`** re-presents the next queued alert in a `Task { @MainActor }` hop so SwiftUI finishes dismissing first.

## Common failure modes

| Symptom | Likely cause |
|---|---|
| "Main actor-isolated ... cannot be used from nonisolated context" | A helper that should be `nonisolated` (see table) or a missing `await` |
| `@Model` crash or data race warnings | A model instance crossed into the `@ModelActor` |
| Row stays in the list after a delete | Delete went through the background context while the model had unsaved main-context edits |
| Widget stale | A mutation path missed `reloadAllTimelines()` |
