# 5. Widget and App Group

## Purpose

`SimplyJobTrackerWidget` is a WidgetKit extension that shows application counts per `JobApplicationStatus`. It is stateless: no coordinators or view models, only `TimelineEntry` views.

## Structure

| File | Role |
|---|---|
| `SimplyJobTrackerWidgetBundle.swift` | `@main` `WidgetBundle` (one widget) |
| `SimplyJobTrackerWidget.swift` | `StaticConfiguration(kind: "SimplyJobTrackerWidget", provider: Provider())`, display name "Job Applications" |
| `JobApplicationEntryProvider.swift` | `Provider: TimelineProvider` (placeholder, snapshot, timeline) |
| `Model/JobApplicationEntry.swift` | `TimelineEntry` with five per-status counts and a computed `total` |
| `Views/WidgetEntryView.swift` | Picks a layout by `widgetFamily`; shows `EmptyStateView` when `total == 0` |
| `Views/TotalOnlyView`, `TotalWithPositiveStatusView`, `TotalWithAllStatusView`, `Views/Common/StatusView` | Layouts for small, medium, large |

> The widget supports small, medium, and large families (`WidgetEntryView` switches on `widgetFamily`; there is no `supportedFamilies` restriction). The Xcode `#Preview` only exercises `.systemSmall`.

## Data path

```
App/Intent write ─▶ SwiftData store in App Group (SimplyJobTracker.sqlite)
                              ▲
Provider.fetchCurrentEntry ───┘  ModelContext(SharedModelContainer.shared).fetch(FetchDescriptor<JobApplication>())
        └▶ count(status) via in-memory filter ─▶ JobApplicationEntry
```

- `getTimeline` returns a **single entry** with `policy: .never`, which schedules no future reload from the widget itself. WidgetKit may still reload the widget on its own (for example when it is added or the system refreshes it), but the app can't rely on that. The app therefore requests a reload whenever its data changes: every service method that creates, deletes, or changes the status of an application calls `WidgetCenter.shared.reloadAllTimelines()`. Interview mutations and the favorite toggle do not, because the widget doesn't display them (see [03](03-data-model-and-persistence.md)).
- `getSnapshot` returns canned numbers when `context.isPreview` (gallery) and real data otherwise.
- Counts filter in memory instead of using a predicate, so you don't need an enum-in-predicate workaround in the extension.

## Shared files (dual target membership)

These compile into **both** the app and widget targets (file-system-synchronized group exceptions in `project.pbxproj`):

- `Common/Enums/JobApplicationStatus.swift` (imports `AppIntents` and `SwiftUI`; colours come from the asset catalog)
- `Common/Resources/SharedModelContainer.swift`
- `Features/Home/Model/JobApplication.swift`
- `Features/Home/Model/Interview.swift`

If you **rename or move** one, re-check target membership in Xcode. Anything these files reference must also exist in the widget target. `SharedModelContainer` uses `Constants.appGroupID`, so check that `Constants` is also compiled for the widget before adding references from shared files to other app-only code.

Other shared state:
- **Status colour assets are duplicated** in both asset catalogs. Change one and you must change the other.
- The widget target builds with **Swift 5** (the app is Swift 6), so don't assume strict-concurrency diagnostics will match.

## App Group and entitlements

- Group ID: `group.arviejhay.SimplyJobTracker` (`Constants.appGroupID`).
- Entitlements: `SimplyJobTracker/SimplyJobTracker.entitlements` and `SimplyJobTrackerWidgetExtension.entitlements` must both list the group.
- `SharedModelContainer.make()` `fatalError`s if `containerURL(forSecurityApplicationGroupIdentifier:)` returns nil, so a signing or entitlement mistake crashes at launch (app) or on first fetch (widget/intent).
- The **app must keep writing through this store**. Opening a separate default container anywhere would split the data and leave the widget stale or empty.

## Making a widget-affecting change: checklist

1. New mutation touching status/count? Add `WidgetCenter.shared.reloadAllTimelines()` after the save.
2. New field the widget should show? Add it to `JobApplicationEntry`, the `Provider` fetch, the views, and confirm model files are in both targets.
3. New dependency in a shared file? Add that file to the widget target too, or avoid the dependency.
4. New status colour? Update both asset catalogs.
